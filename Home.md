# Context
***
Windows filesystem  
SAS Enterprise Guide  

# Purpose
Compile a list of all available SAS code (embedded, point&click generated and sas code files) within  
a file system folder and all its contents  

> extension:  
>   
> Once known which code is available, that code can be searched for calls to other code. With this information it becomes more simple, before modifying code, to found out which other code might be affected by this modifications  
>   
> Knowing what code exist, it should be possible to retrieve by which program certain output is produced

# Why  
For some years my colleagues and I are developping EG (SAS Enterprise guide) projects, programs and macro's.  
Macros are often called from other macros and programs. But all these objects appear to be constantly subject to change, resulting in sequential versions. And so it is not always clear which version of a macro is called from various versions of another macro or from a program.  

This problem can be solved partly by correct, full and up to date documentation. But when modifying a macro or a program, it is also often necessary to quickly see what other macros and programs are affected by this modification.

To the best of our knowledge, SAS does not offer a solution for this yet. So we try to make that solution ourselves.  
For this we initially need an overview of all code in all projects and macros stored outside projects.  
From there, we can retrieve all defined macros with the location where they are stored (file system path or project and object name within the project), date and time stamps, and the type (embedded in project, code generated bij point&click, of external). Once the name and other properties of all defined macros are known, we can see which macros are called from which program or macro.  

> Challenge:  
> * Over the years, in the absence of disk space, we have compressed several project-folders (containing one or more EG-projects, often subfolders with output or macro definitions)  However, to search for code, there must be access to certain extracted files.
> * EG projects are in fact also compressed folders, with an XML file that contains the full project definition, and subfolders for each object in the project. In order to be able to identify an retrieve embedded code, we need to extract certain files from the EG file (extension '.egp').  
> (see unzip.vbs)  


