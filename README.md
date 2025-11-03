Minimal repo for https://github.com/phpstan/phpstan/discussions/13755

Steps:
1. Checkout repo
1. install composer packages `composer i`
1. run phpstan `./deploy/app/vendor/bin/phpstan analyze --memory-limit 2G -v ./deploy/app/include ./deploy/app/config ./deploy/app/services ./tests`

Note:

* The directory structure is like we use in our current project
* except for a single php file (containing just `<?php`) no additional php file is needed

## result

```
mark.roeling@laptop-MR24 ~/p/p/phpstan-discussion-13755 (main) [1]> ./deploy/app/vendor/bin/phpstan analyze --memory-limit 2G -v ./deploy/app/include ./deploy/app/config ./deploy/app/services ./tests
 1/1 [▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓] 100% < 1 sec

 ------ ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- 
  Line   deploy/app/vendor/phpstan/phpstan-doctrine/stubs/MongoClassMetadataInfo.stub                                                                                           
 ------ ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- 
  40     Template type T is declared as covariant, but occurs in invariant position in return type of method Doctrine\ODM\MongoDB\Mapping\ClassMetadata::getReflectionClass().  
 ------ ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- 

 ------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------- 
  Line   deploy/app/vendor/phpstan/phpstan-doctrine/stubs/ORM/Mapping/ClassMetadataInfo.stub                                                                                
 ------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------- 
  59     Template type T is declared as covariant, but occurs in invariant position in return type of method Doctrine\ORM\Mapping\ClassMetadataInfo::getReflectionClass().  
 ------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------- 

 ------ ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- 
  Line   deploy/app/vendor/phpstan/phpstan-doctrine/stubs/Persistence/Mapping/ClassMetadata.stub                                                                                
 ------ ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- 
  20     Template type T is declared as covariant, but occurs in invariant position in return type of method Doctrine\Persistence\Mapping\ClassMetadata::getReflectionClass().  
 ------ ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- 

                                                                                                                        
 [ERROR] Found 3 errors                                                                                                 
                                                                                                                        

Elapsed time: 0.59 seconds
Used memory: 68.5 MB

```
