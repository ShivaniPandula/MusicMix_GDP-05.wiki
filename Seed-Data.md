### [Music Mix SQL File](https://github.com/ShivaniPandula/MusicMix_GDP-05/blob/main/final_submission/demo/music_mix.sql)

## Instructions for loading the test data into the database:

### Clone the Repository

Ensure you have the latest version of the repository cloned on your local machine:

`git clone https://github.com/ShivaniPandula/MusicMix_GDP-05.git`

`cd MusicMix_GDP-05`

### Database Setup

Ensure your database is set up and running. For this example, we'll assume you are using MySQL.

### Create a new database for testing:

`CREATE DATABASE musicmix_test;`


### Import the Schema: Import the SQL schema file to set up the necessary tables:

`mysql -u your_username -p musicmix_test < music_mix.sql`

Replace your_username with your MySQL username. You will be prompted to enter your MySQL password after running this command.

### Load Seed Data: Load the seed data into the database:

`mysql -u your_username -p musicmix_test < music_mix.sql`

