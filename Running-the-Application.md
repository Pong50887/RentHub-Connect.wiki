## 1. After you've finished the [[Installation]] Tutorial
you can run the application; run this in your terminal from the project directory
```commandline
python manage.py runserver
```
if static files did not load properly, quit previous (CTRL+C) and use this instead
```commandline
python manage.py runserver --insecure
```

## 2. Use your web browser of choice

type this in your web browser's URL bar
```url
localhost:8000
```

or
```url
127.0.0.1:8000
```
### And you should be redirected to the renthub home page
<img width="1440" alt="Screenshot 2567-11-23 at 21 45 27" src="https://github.com/user-attachments/assets/93eaa32c-bda3-479f-a916-51119e651072">

**!Caution** Some web browser may block the application due to security concerns (like Safari) <br>
Try Google Chrome or Brave.

## 3. Saving data
Your data are saved to cloud database (neon.tech Postgres, Amazon S3) up-to-date in real-time <br>
But if you want to save your questions and choices locally <br>
To save your data <br>

Windows
```commandline
python manage.py dumpdata auth.user --indent 4 > data\users.json
```

Mac/Linux
- users
```commandline
python3 manage.py dumpdata auth.user --indent 4 > data/users.json
```

- app models
  
Windows
```commandline
for %model in (user, announcement, feature, maintenancerequest, notification, propertyowner, rental, rentalpayment, renter, room, roomimage, roomtype, transaction) do (
    python manage.py dumpdata <yourappname>.%model --indent 4 > data\%model%.json
)
```

Mac/Linux
```commandline
for model in user announcement feature maintenancerequest notification propertyowner rental rentalpayment renter room roomimage roomtype transaction; do
    python3 manage.py dumpdata <yourappname>.$model --indent 4 > data/${model}.json
done
```

To save your media files  <br>
First, download awscli  <br>

Windows
```commandline
choco install awscli
```

Mac/Linux
```commandline
brew install awscli
```

log in to your amazon cli
```
aws configure
```

input your aws configuration data  <br>
If the aws configuration data is correct, then you'd be able to load media into media/ with
```commandline
aws s3 sync s3://<your-bucket-name> --region <your-region-name> media/  
```

## 4. Terminate the running application
`Ctrl+C` to stop the running web application.
If you've accidentally pressed `Ctrl+Z` and can't run the application again,
follow these instructions
1. Type this in your terminal
For Mac/Linux <br>
**sudo is added to execute the command with superuser(root) privileges**
```commandline
sudo lsof -i :8000
//The second column of the output is the <PID>
```
Then replace <PID> in this code below and run,
```commandline
sudo kill <PID>
//or
sudo kill -9 <PID>
```
or 

Mac
Searching the PID in your Activity Moniter, right click, and press Quit.

For Windows <br>
```commandline
netstat -ano | findstr :8000
//The last column is the <PID>
```
Then replace <PID> in this code below and run,
```commandline
taskkill /PID <PID> /F
```

## 5. Exit virtual environment
run this in your virtual environment
```commandline
deactivate
```
