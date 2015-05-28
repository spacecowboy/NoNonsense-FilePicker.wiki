By default, the SD-card picker will display all files in alphabetical order. But what if you want a different sort-order?

The actual listing of files is done in the `getLoader()` method, which actually does quite a few things so we can just copy paste the entire method. The `FilePickerFragment` uses SortedList to display the files, and the callback given to SortedList has a compare method which controls the sorting. Here's an example which instead sorts first by file-extension, and then by name:

```java
                    //...
                    public int compare(File lhs, File rhs) {
                        if (lhs.isDirectory() && !rhs.isDirectory()) {
                            return -1;
                        } else if (rhs.isDirectory() && !lhs.isDirectory()) {
                            return 1;
                        }
                        // This was the previous behaviour for all file-file comparisons. Now it's
                        // only done if the files have the same extension, or no extension.
                        else if (getExtension(lhs) != null && getExtension(lhs).equalsIgnoreCase(getExtension(rhs)) ||
                                getExtension(lhs) == null && getExtension(rhs) == null) {
                            return lhs.getName().compareToIgnoreCase(rhs.getName());
                        }
                        // Otherwise, we sort on extension placing files with no extension last.
                        else if (getExtension(lhs) != null && getExtension(rhs) != null) {
                            // Both have extension, just compare extensions
                            return getExtension(lhs).compareToIgnoreCase(getExtension(rhs));
                        } else if (getExtension(lhs) != null) {
                            // Left has extension, place it first
                            return -1;
                        } else {
                            // Right has extension, place it first
                            return 1;
                        }
                    }
                    //...
```

### Before and After
<img src="https://github.com/spacecowboy/NoNonsense-FilePicker/blob/master/screenshots/sorting_before.png?raw=true" width="30%" alt="Before"/>
<img src="https://github.com/spacecowboy/NoNonsense-FilePicker/blob/master/screenshots/sorting_after.png?raw=true" width="30%" alt="After"/>

### Full Fragment code

```java
import android.os.FileObserver;
import android.support.annotation.NonNull;
import android.support.v4.content.AsyncTaskLoader;
import android.support.v4.content.Loader;
import android.support.v7.util.SortedList;
import android.support.v7.widget.util.SortedListAdapterCallback;

import com.nononsenseapps.filepicker.FilePickerFragment;

import java.io.File;

public class FilteredFilePickerFragment extends FilePickerFragment {

    /**
     *
     * @param file
     * @return The file extension. If file has no extension, it returns null.
     */
    private String getExtension(@NonNull File file) {
        String path = file.getPath();
        int i = path.lastIndexOf(".");
        if (i < 0) {
            return null;
        } else {
            return path.substring(i);
        }
    }

    @Override
    public Loader<SortedList<File>> getLoader() {
        return new AsyncTaskLoader<SortedList<File>>(getActivity()) {

            FileObserver fileObserver;

            @Override
            public SortedList<File> loadInBackground() {
                File[] listFiles = currentPath.listFiles();
                final int initCap = listFiles == null ? 0 : listFiles.length;

                SortedList<File> files = new SortedList<>(File.class, new SortedListAdapterCallback<File>(getDummyAdapter()) {
                    @Override
                    public int compare(File lhs, File rhs) {
                        if (lhs.isDirectory() && !rhs.isDirectory()) {
                            return -1;
                        } else if (rhs.isDirectory() && !lhs.isDirectory()) {
                            return 1;
                        }
                        // This was the previous behaviour for all file-file comparisons. Now it's
                        // only done if the files have the same extension, or no extension.
                        else if (getExtension(lhs) != null && getExtension(lhs).equalsIgnoreCase(getExtension(rhs)) ||
                                getExtension(lhs) == null && getExtension(rhs) == null) {
                            return lhs.getName().compareToIgnoreCase(rhs.getName());
                        }
                        // Otherwise, we sort on extension placing files with no extension last.
                        else if (getExtension(lhs) != null && getExtension(rhs) != null) {
                            // Both have extension, just compare extensions
                            return getExtension(lhs).compareToIgnoreCase(getExtension(rhs));
                        } else if (getExtension(lhs) != null) {
                            // Left has extension, place it first
                            return -1;
                        } else {
                            // Right has extension, place it first
                            return 1;
                        }
                    }

                    @Override
                    public boolean areContentsTheSame(File file, File file2) {
                        return file.getAbsolutePath().equals(file2.getAbsolutePath()) && (file.isFile() == file2.isFile());
                    }

                    @Override
                    public boolean areItemsTheSame(File file, File file2) {
                        return areContentsTheSame(file, file2);
                    }
                }, initCap);


                files.beginBatchedUpdates();
                if (listFiles != null) {
                    for (java.io.File f : listFiles) {
                        if (f.isDirectory()) {
                            files.add(f);
                        } else if ((mode == MODE_FILE || mode == MODE_FILE_AND_DIR)) {
                            files.add(f);
                        }
                    }
                }

                files.endBatchedUpdates();

                return files;
            }

            /**
             * Handles a request to start the Loader.
             */
            @Override
            protected void onStartLoading() {
                super.onStartLoading();

                // handle if directory does not exist. Fall back to root.
                if (currentPath == null || !currentPath.isDirectory()) {
                    currentPath = getRoot();
                }

                // Start watching for changes
                fileObserver = new FileObserver(currentPath.getPath(),
                        FileObserver.CREATE |
                                FileObserver.DELETE
                                | FileObserver.MOVED_FROM | FileObserver.MOVED_TO
                ) {

                    @Override
                    public void onEvent(int event, String path) {
                        // Reload
                        onContentChanged();
                    }
                };
                fileObserver.startWatching();

                forceLoad();
            }

            /**
             * Handles a request to completely reset the Loader.
             */
            @Override
            protected void onReset() {
                super.onReset();

                // Stop watching
                if (fileObserver != null) {
                    fileObserver.stopWatching();
                    fileObserver = null;
                }
            }
        };
    }
}
```