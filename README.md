# quick-wordpress-containers
A Docker Compose with the express goal of standing up a quick website for the purposes of testing web servers

# First Use
1. Clone the repository
2. Edit the compose.yml to edit the database credentials
3. Edit the nginx.conf to comment out the ssl (443) block for first run
4. Run with `docker compose up -d`
5. Run the certbot first run with:

After first run, if there's no issues, restore the nginx config ssl block, and `docker compose restart` should get you there.

Finally, you will be able to go to the hostname and do the wordpress install.

