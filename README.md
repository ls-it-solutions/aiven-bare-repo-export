# aiven-mirror-repo-export
aiven-mirror-repo-export  for elasticsearch-connector-for-apache-kafka and  jdbc-connector-for-apache-kafka

This repo uses the github actions to create release artifacts
consisting of the mirror repos of 
- https://github.com/Aiven-Open/elasticsearch-connector-for-apache-kafka
- https://github.com/Aiven-Open/jdbc-connector-for-apache-kafka

Only the 2 latest releases are kept.

Only changes in exported repos lead to new release.

## importing into target repo

* Create empty target repo on your server.
* Unpack the zip files from the release and open a shell in the `*.git` folder and execute in each
  ```
  git remote set-url origin target-repo-url
  git push --mirror origin
  ```
