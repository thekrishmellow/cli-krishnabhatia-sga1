# File System and Link Analysis -- Summary of Findings

## Summary of Findings

During this experiment, I created an original file, a hard link, and a
symbolic link to understand how Linux links work. I observed that the
original file and the hard link shared the same inode number, while the
symbolic link had a different inode because it only stores the path to
the original file.

After deleting the original file, the hard link continued to work and
the file contents remained accessible. However, the symbolic link became
broken because its target file no longer existed. This demonstrated the
key behavioral difference between hard links and symbolic links.

Using Linux utilities such as `ls -li` and `stat`, I collected metadata
including inode numbers, file permissions, ownership, timestamps, and
link counts. These commands helped me understand how Linux manages files
internally.

Overall, this experiment showed that hard links provide a direct
reference to the file's inode, making them more resilient when the
original filename is removed. In contrast, symbolic links are more
flexible because they can point to files across different file systems,
but they become invalid if the target file is deleted.
