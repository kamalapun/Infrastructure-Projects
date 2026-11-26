Other commonly used commands
File and directory operations commands
ls - List Files and Directories: With the ls command, users can obtain a detailed listing of files and directories in their current location. This command reveals valuable information such as file permissions, ownership, size, and modification dates.
pwd - Print Current Working Directory: The pwd command displays the full path of the current working directory, making it easy to ascertain your location within the file system.
mv - Move and Rename: When you need to reorganize your files or give them a new name, the mv command comes to your rescue. It facilitates both file moving and renaming operations.
cp - Copy Files and Directories: The cp command is indispensable for duplicating files or creating backups. It allows you to copy files and directories from one location to another.
rm - Remove Files and Directories: The rm command lets you delete files and directories permanently. Caution is advised, as there is no undo functionality.
chmod - Change File Permissions: The chmod command is used to control who can read, write, or execute your files. It adjusts file permissions to enhance security.
chown - Change Ownership: To transfer ownership when another user group needs the file the chown command is employed.
System management and administration commands
su or sudo - Switch User and Super User: Elevate your privileges with su (Switch User) or sudo (Super User Do) commands. They empower you to execute commands with heightened permissions, which is crucial for system-wide changes.
apt-get (sudo) - Package Management (Debian-based): apt-get is your gateway to managing software packages on Debian-based systems like Ubuntu. It assists in installing, upgrading, and removing software with ease.
yum vs apt - Package Management Dilemma: A choice between yum (RPM-based) and apt (Debian-based) package managers often arises. Each caters to different Linux distributions, such as CentOS and Ubuntu.
Networking and connectivity commands
ip - Network Interface and Routing: The ip command grants insight into network interfaces and routing, enabling the configuration and troubleshooting of networking settings.
df - Display Disk Space: The df command provides a comprehensive view of disk usage across various file systems to keep tabs on available disk space.
grep - Search with Regular Expressions: When searching for specific patterns within files, the grep command, armed with regular expressions, proves invaluable.
find - Search for Files and Directories: The find command lets you traverse directory hierarchies in search of files and directories matching specific criteria.
dig - Query DNS Servers: Need to resolve domain names or fetch DNS records? The dig command interfaces with DNS servers, providing valuable information for network management.
Text manipulation and editing commands
cat - Concatenate and Display Content: Display the contents of a file using the cat command, essential for quick peeks into file details.
nano - Text Editing in the Terminal: When a lightweight text editor is needed right from the terminal, nano makes quick edits a breeze.
Data archiving and transfer commands
tar - Archive and Compress: The tar command combines files into an archive and optionally compresses them, facilitating efficient storage and transportation.
rsync - Synchronize Files and Directories: For seamless file synchronization between local and remote systems, the rsync command proves its worth.
Tab key, paths, and directories
You do not need to type the full name of the directory. The terminal window can do that for you by typing the first part of its name and then pressing the Tab key. So, the command:

1
cd App\<tab\>

Copied!

Wrap Toggled!
Would result in the command line displaying:

1
cd Applications

Copied!

Wrap Toggled!
Then, press Enter, and you change directories to the Applications folder.

If you want to access a file in a parent directory, type:

1
cd ../\<folder name\>

Copied!

Wrap Toggled!
The tab key works the same by autocompleting the folder name.

Command history
To access previously typed commands, repeatedly press the up arrow on your keyboard to find the command you want to use. Using the up arrow on the command line serves to access previous commands starting with the most recent command entered.

