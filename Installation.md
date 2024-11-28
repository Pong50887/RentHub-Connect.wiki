## Installation
### 1. Clone the repository
Run this in your terminal
```
git clone https://github.com/Pong50887/RentHub-Connect
```
### 2. Navigate to the project directory
```commandline
cd RentHub-Connect
```
### 3. Create a virtual environment
```commandline
python -m venv myenv
```
### 4. Activate the Virtual environment
For Mac/Linux
```commandline
source myenv/bin/activate
```
For Windows
```commandline
.\myenv\Scripts\activate
```
### 5. Install requirements
```
pip install -r requirements.txt
```
### 6. Create your own .env file
In the `sample.env` file, we have provided everything necessary to run the file,
So you can duplicate and rename it to `.env`
#### To create a .env file in terminal
For Mac/Linux
```commandline
cp sample.env .env
```
For windows
```commandline
copy sample.env .env
```

You'll have to create your own neon.tech Postgre database and Amazon S3 to connect with the application <br>
Follow these tutorial, you only have to get values for your .env <br>
[neon.tech Postgre database](https://www.youtube.com/watch?v=kvIK2NpuF2I) <br>
[Amazon S3 tutorial](https://www.youtube.com/watch?v=JQVQcNN0cXE) <br>


### 7. Migrate
```commandline
python manage.py migrate
```

### 8. Run tests
```commandline
python manage.py test
```

### 9. Load data
Media files 
First, download awscli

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
input your aws configuration data

If the aws configuration data is correct, then you'd be able to load media/ into S3 with
```commandline
aws s3 sync media/ s3://<your-bucket-name> --region <your-region-name>

```

Relational files

For Windows
```commandline
for %f in (data\*.json) do python manage.py loaddata "%f"
```

For Mac/Linux
```commandline
for file in data/*.json; do
    python manage.py loaddata $file
done
```
if you ran into loaddata errors, you simply rerun those commands again until no error reports appears

[[Running the application]]