Bulk File Renamer in Python
Project Overview

Managing a large number of files with unclear or inconsistent names can be difficult and time-consuming. Renaming them one by one is inefficient and increases the chance of errors.

This project provides a Python solution to rename files in bulk based on a user-defined pattern. The program scans a directory, identifies matching files, and renames them sequentially using a new base name while keeping the original file extensions.

Problem Statement

Often, we have a large number of files in a directory with names that do not follow a specific pattern or are not easy to understand. Renaming each file manually can be time-consuming and error-prone.

To solve this problem, this Python program takes:

a directory path

a file matching pattern

a new base name

It then renames all matching files automatically.

Features

Rename multiple files at once

Match files using patterns like *.txt, *.csv, image_*

Preserve original file extensions

Rename files in a clean sequential format

Simple and beginner-friendly Python code

Optional preview mode for safer execution

Technologies Used

Python

os module

fnmatch module

Python Code
import os
import fnmatch

def bulk_rename_files(directory, old_pattern, new_base_name, preview=False):
    """
    Rename all files in a directory that match a pattern.

    Parameters:
        directory (str): Path to the folder
        old_pattern (str): Pattern to match files (example: *.txt)
        new_base_name (str): New base name for renamed files
        preview (bool): If True, only preview changes without renaming
    """

    if not os.path.exists(directory):
        print("Error: Directory does not exist.")
        return

    matching_files = [f for f in os.listdir(directory) if fnmatch.fnmatch(f, old_pattern)]
    matching_files.sort()

    if not matching_files:
        print("No files found matching the pattern.")
        return

    for count, filename in enumerate(matching_files, start=1):
        old_path = os.path.join(directory, filename)
        extension = os.path.splitext(filename)[1]
        new_filename = f"{new_base_name}_{count}{extension}"
        new_path = os.path.join(directory, new_filename)

        if preview:
            print(f"[PREVIEW] {filename} --> {new_filename}")
        else:
            os.rename(old_path, new_path)
            print(f"Renamed: {filename} --> {new_filename}")

    if preview:
        print("\nPreview completed. No files were renamed.")
    else:
        print("\nBulk renaming completed successfully.")


# Example usage
directory_path = input("Enter directory path: ")
file_pattern = input("Enter file pattern (example: *.txt): ")
new_name = input("Enter new base name: ")
preview_choice = input("Preview only? (yes/no): ").strip().lower()

preview_mode = preview_choice == "yes"

bulk_rename_files(directory_path, file_pattern, new_name, preview=preview_mode)
Example Input
Enter directory path: C:/Users/Jumma/Documents/files
Enter file pattern: *.txt
Enter new base name: document
Preview only? (yes/no): no
Example Output
Renamed: report1.txt --> document_1.txt
Renamed: report2.txt --> document_2.txt
Renamed: report3.txt --> document_3.txt

Bulk renaming completed successfully.
Before and After Example
Before

report1.txt

report2.txt

report3.txt

After

document_1.txt

document_2.txt

document_3.txt

Use Cases

This project is useful for:

organizing report files

renaming image datasets

managing CSV or Excel exports

cleaning up project folders

preparing files for analysis or upload

Why This Project Matters

This project demonstrates practical Python automation skills. It shows how Python can be used to solve real-world file management problems efficiently. It is especially useful for beginners, data analysts, and anyone working with large groups of files.

Skills Demonstrated

Python programming

File handling

Directory operations

Pattern matching

Automation

Problem solving

Future Improvements

Add support for custom numbering formats

Allow renaming in subfolders

Add date or timestamp to new filenames

Build a GUI version using Tkinter

Add logging for renamed files

Conclusion

The Bulk File Renamer project is a simple but powerful Python automation tool that saves time and reduces manual effort. It is a great beginner-friendly project for showcasing file handling and automation skills in Python.
