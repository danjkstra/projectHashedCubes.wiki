## Actors
* researcher: users may start the program, set the input and interact with the GUI interface.

* Database: the database is an actor that stores our data to be referenced by the program, through pointer like methods we can refer to lines of data from an input data set, should only be filled at the beginning of the program when we fill it with the user input

* GUI api: most likely will use a lan based system for hashed cubes to communicate results and updates to the gui maps and charts, also will send requests to the hashed cubes, 

* hashed cubes api: will be receiving and replying queries as well as interacting with the data base will probably communicate differently between the two 

* external input api: (remove if uneeded) there might be an api we use to convert data 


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

CaseNo 1:  
Actors:   
goals: 
main task:  
exceptions:  
variations:  
info required:  
info produced:  
info desired:  

## Design Storyboards

## Domain Models

## Users Bots and Actions class diagram

## General Class Diagrams

## System Architecture

## System Architecture Diagrams


todo add in the headers