#LibreChat Docker Set Up

#Docker Commands

##pull latest images
sudo docker compose -f docker-compose.yml -f docker-compose.override.yml pull

##Start Services
sudo docker compose -f docker-compose.yml -f docker-compose.override.yml up

##Stop Services

sudo docker compose -f docker-compose.yml -f docker-compose.override.yml down


##Restart Services
sudo docker compose -f docker-compose.yml -f docker-compose.override.yml restart

#Access
Once running, LibreChat will be accessible at:

URL: http://localhost:3080
Port: 3080

#Notes

Use the -d flag when you want the process to detach from the terminal
This allows the container to keep running when you log off or close the terminal
