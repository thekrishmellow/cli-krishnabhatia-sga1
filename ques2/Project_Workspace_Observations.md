# Secure Project Workspace Setup -- Observations

## 1. Directory Structure Created

**Observation:**\
I created a dedicated project workspace with separate folders for
documents, source code, and reports. Organizing files into different
directories makes the project easier to manage and helps keep related
files in their respective locations.

------------------------------------------------------------------------

## 2. File Permissions Before Modification

**Observation:**\
Before changing the permissions, the files and directories had the
default permissions assigned by Linux. These permissions are determined
by the system's default settings and the current umask value.

------------------------------------------------------------------------

## 3. File Permissions After Modification

**Observation:**\
I modified the permissions using the `chmod` command to provide
controlled access. The owner has full permissions, the group has limited
access, and other users have no access. This helps improve the security
of the project workspace.

------------------------------------------------------------------------

## 4. Ownership Details

**Observation:**\
The ownership information showed that the project workspace belongs to
my user account and its associated group. Linux uses ownership along
with permissions to determine who can access or modify files and
directories.

------------------------------------------------------------------------

## 5. Umask Value Used

**Observation:**\
The `umask` value determines the default permissions assigned to newly
created files and directories. It removes specific permission bits from
the system defaults to provide a secure starting point for new files.

------------------------------------------------------------------------

## 6. How Permissions Protect Project Data

**Observation:**\
Linux file permissions help protect project data by restricting
unauthorized access. By allowing only the owner full control and
limiting access for others, important files are protected from
accidental modification, deletion, or unauthorized viewing.
