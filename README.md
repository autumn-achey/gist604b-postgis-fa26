# Post GIS Database Orchestration

**Student:** Autumn Achey
**Course:** GIST 604B – Open Source GIS
**Module:** M4 - PostGIS Database Orchestration
**University of Arizona**

## Project Description
This project is used to develop foundational and applied skills in PostGIS spatial databases using real-world datasets. This project includes the use of SQL queries, spatial joins, and geometry operations.

## Tools and Technologies
- PostGIS

## What I Did
- Created a PostgreSQL database
- Imported spatial data
- Completed various SQL assignments using SQL queries, geometry queries, spatial relationship queries, and spatial join queries

## How to View / Run
1. Start the PostGIS database contained in Codespaces terminal:

    docker compose up -d
    docker ps

3. Connect VS Code and initialize the nyc database with PostGIS:
   
    Open the PostgreSQL explorer and add a connection to localhost: 5432
   
5. Download and extract the NYC dataset:
   
    mkdir -p data/nyc
    cd data/nyc
    wget https://s3.amazonaws.com/s3.cleverelephant.ca/postgis-workshop-2020.zip
unzip postgis-workshop-2020.zip

7. Load the shapefiles into public in the nyc database:
    shp2pgsql -s 26918 postgis-workshop/data/nyc_neighborhoods.shp public.nyc_neighborhoods | psql -h localhost -U postgres -d nyc
shp2pgsql -s 26918 postgis-workshop/data/nyc_census_blocks.shp public.nyc_census_blocks | psql -h localhost -U postgres -d nyc
shp2pgsql -s 26918 postgis-workshop/data/nyc_streets.shp public.nyc_streets | psql -h localhost -U postgres -d nyc
shp2pgsql -s 26918 postgis-workshop/data/nyc_subway_stations.shp public.nyc_subway_stations | psql -h localhost -U postgres -d nyc

9. Run and View SQL query solutions:
    
    Open the query files in sql folder
    With the PostgreSQL explorer open on the nyc database, highlight SQL lines and run query to view results

## Repository Structure
- SQL folder: includes all sql assignments used in this project
