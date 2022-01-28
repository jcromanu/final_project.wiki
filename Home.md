### Final project wiki 

## About

The purpose of this wiki is to document all the best practices related to programming with go and go-kit .This document is divided in two parts .

Issue : hardcoded users and passwords  
Description : sensitive information is hardcoded into the files which could be exploited by someone outside who has access to the code or modified to create a certain behavior
Solution : create env variables instead of hardcoding into the program files or adding them to configuration files
Suggestion : use the library https://github.com/caarlos0/env to retrieve env configuration 

Issue : interface types defined in struct definition files 
Description : interface types are defined into the struct files that implement the interface exposing the expected behavior of the caller and making the implementation dependent of the struct file modification 
Solution : create interface types in the files who make use of this interfaces to avoid coupling of files 
Suggestion : create the interface as many times as needed in different files to avoid depending on one file definition 

