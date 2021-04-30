## Actors
* researcher: users may start the program, set the input and interact with the GUI interface.

* Database: the database is an actor that stores our data to be referenced by the program, through pointer like methods we can refer to lines of data from an input data set, should only be filled at the beginning of the program when we fill it with the user input

* GUI api: most likely will use a lan based system for hashed cubes to communicate results and updates to the gui maps and charts, also will send requests to the hashed cubes, 

* hashed cubes api: will be receiving and replying queries as well as interacting with the data base will probably communicate differently between the two 

* input converter api: (remove if uneeded) there might be an api we use to convert data 


## Scenarios
* researcher wants to add their data to the application
* input api inputting the data into storage database 
* hashed cubes accessing the storage database for value based data
* hashed cubes api feeding the computed data the the gui api
* (remove if unneeded) gui api feeds data to the heatmaps and statistics api 
* researcher will request 1 of a handful of queries to the gui api
* gui api relaying commands to hashed cubes api 
* (removed if unneeded) hashed cubes api gathering data from storage db
* hashed cubes api relaying results to gui api 
* researcher modifying map zoom lvl   
there is more but will add later

## Use Cases  

formatting 
Actors:   
goals: 
main task:  
exceptions:  
variations:  
info required:  
info produced:  
info desired:  


CaseNo 1: researcher convert input  
  Actors:        researcher, converter  
  goals:         to prepare data to match the schema (and format it for db not sure if we do this or use own method)  
  permissions:   need read perms to the file in its location, might need write perm to a tmp location  
  preconditions: input file needs to be in predefined format(see section X more info), we need a schema to go off of, (needs to be complete maybe)  
  main task:     researcher feeding files to converter to receive data in a format our program can use  
  exceptions:    if researcher data already exists in sql db we probably good to go no conversion  
  variations:    might find premade code for this problem that works for us (will note and use that instead)  
  info required: input file format, file path, tmp file path, (missing something)  
  info produced: success message, data, in correct format,  
  info desired:  unsure  
  

## Design Storyboards

## Domain Models

## Users Bots and Actions class diagram

## General Class Diagrams

## System Architecture

## System Architecture Diagrams


todo add in the headers