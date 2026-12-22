# CVFS-using-c-programinCustom Virtual File System (CVFS)

A Memory-Based Virtual File System Implementation Using C Programming

📌 Project Overview

Custom Virtual File System (CVFS) is a mini file system developed using C programming language. It simulates the fundamental operations of a traditional file system, including file creation, opening, reading, writing, closing, and deletion.

The project demonstrates core Operating System concepts such as Inode Management, File Descriptor Management, Memory Allocation, File Permissions, and File Table Management.

Unlike a traditional operating system file system, this project currently maintains files and their contents in memory.

🎯 Project Objectives

- Understand internal file system architecture.
- Implement Inode-based file management.
- Manage file descriptors and open file tables.
- Perform file operations using C programming.
- Implement file access permissions.
- Understand memory allocation and deallocation.
- Handle file-related errors efficiently.

🛠️ Technology Stack

- Programming Language: C
- Concepts: Data Structures, Pointers, Linked Lists
- Operating System Concepts: File System, Inode Management, File Descriptors
- Memory Management: Dynamic Memory Allocation
- Development Tools: VS Code, GCC Compiler
- Version Control: Git & GitHub

⚙️ Architecture

The project consists of the following major components:

1. BootBlock: Stores boot information of the virtual file system.
2. SuperBlock: Maintains total and available Inode information.
3. Inode: Stores file metadata, permissions, size, and memory buffer.
4. FileTable: Maintains read offset, write offset, access mode, and Inode reference.
5. UAREA: Maintains process information and User File Descriptor Table.
6. DILB: Maintains the linked list of available Inodes.

🚀 Implemented Features

Feature| Description
File Creation| Create new regular files
File Opening| Open existing files
File Closing| Close opened file descriptors
Read Operation| Read data from files
Write Operation| Write data into files
File Deletion| Delete existing files
File Permissions| Read and Write access control
File Statistics| Display file metadata
File Listing| Display available files
Error Handling| Handle invalid operations and resource errors

💻 Supported Commands

Command| Description
"help"| Display available commands
"man"| Display command manual
"creat"| Create a new file
"open"| Open an existing file
"close"| Close an opened file
"read"| Read file contents
"write"| Write data into a file
"stat"| Display file information
"ls"| List available files
"ls -a"| Display files with metadata
"unlink"| Delete an existing file
"clear"| Clear terminal
"exit"| Terminate CVFS

📂 Project Configuration

Current implementation uses the following configurations:

- Maximum Inodes: 5
- Maximum File Size: 50 Bytes
- Maximum Open File Table Entries: 5

🔧 Installation & Execution

Step 1: Clone Repository

git clone YOUR_GITHUB_REPOSITORY_URL

Step 2: Navigate to Project Directory

cd Custom-Virtual-File-System

Step 3: Compile the Program

gcc main.c -o cvfs

Step 4: Run the Application

./cvfs

On Windows, run:

cvfs.exe

🧪 Sample Execution

Marvellous CVFS : > creat Pruthvi.txt 3

File successfully created with FD : 3

Marvellous CVFS : > write 3

Enter the data that you want to write into the file

Hello World

11 bytes gets successfully written into the file

Marvellous CVFS : > read 3 11

Read operation is successful

Data from file is :

Hello World

🧠 Key Learning Outcomes

- Understanding Inode-based file system architecture.
- Practical implementation of Linked Lists.
- Working with pointers and structures in C.
- Managing file descriptors and reference counts.
- Implementing file access permissions using bitwise operators.
- Understanding dynamic memory allocation.
- Handling file system operations and errors.

⚠️ Current Limitations

- Files are stored in RAM.
- File data is not persistent after program termination.
- Maximum file size is limited to 50 bytes.
- Maximum number of Inodes is limited to 5.
- This implementatiog
