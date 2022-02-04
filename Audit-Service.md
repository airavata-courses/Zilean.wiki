# Working 
This microservice is used to keep track of the audit data of users. 
## Setup  
Here database used is the PostgreSQL database. So we need to do setup for the database as below. 

Install Postgres 11.6 

- psql postgres
- create database audit_service_test;
- create user audit_service_test with encrypted password 'audit_service_test';
- grant all privileges on database audit_service_test to audit_service_test;

## How to Run Application

- Install npm of version 6.4.1
- npm -v 
- Install node v10
- node -v
- npm install 
- npm run db:all:migrate
- npm start
- Create migration 
    -  sequelize migration:generate --name [migraton-name]

## Service port 
Port - 5001
## API Documentation

https://documenter.getpostman.com/view/4946631/UVeCRTx3


