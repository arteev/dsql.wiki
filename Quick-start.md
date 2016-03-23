Quick start

Ok! Let's go!

### We create a repository and fill it

    mkdir $HOME/myrepo
    cd  $HOME/myrepo
    dsql -r repository.sqlite db add --code DBONE --uri $HOME/myrepo/db1.sqlite --engine sqlite3

Check it
   
    dsql db list

List of databases

   Id On Code     Engine   URI                              Tags                
   1 +  DBONE    sqlite3  /home/inf/myrepo/db1.sqlite                          
   2 +  DBTWO    sqlite3  /home/inf/myrepo/db2.sqlite            


### Create databases DBONE and DBTWO

You can use existing databases, modify the connection string _uri_ in the previous step.