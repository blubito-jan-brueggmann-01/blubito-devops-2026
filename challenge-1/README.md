# Workground task for 04.12.26

## Introduction

For todays workshop we want to create a docker compose file to use locally on our workstation.
The

# Acceptance Criterias

## Acceptance Criteria 1
We want our containers to have their own container network, seperated from every other network

## Acceptance Criteria 2
We dont use any default credentials or passwords. We want to be able to define them dynamically when starting the container/docker compose

## Acceptance Criteria 3
Postgresql should not be accessible from outside our container network

## Acceptance Criteria 4
Postgresql should store its datafiles in a directory on our local workstation

## Acceptance Criteria 5
The postgresql container should be accessible as "database" from other containers

## Acceptance Criteria 6
pgadmin should be accessible from our local workstation but NOT from outside of our workstation

## Acceptance Criteria 7
pgadmin should not start until postgresql has started successfully

## Acceptance Criteria 8
We can log into pgadmin with the credentials we defined

## Acceptance Criteria 9
We can add the postgresql database into our pgadmin given the credentials we defined (and hostname "database")

## Acceptance Criteria 10
We can view the logs of both containers