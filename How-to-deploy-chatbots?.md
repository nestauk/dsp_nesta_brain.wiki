Instructions on deploying or updating your live streamlit apps on EC2

- [Deploying](#deploying): if you're deploying a new app on a fresh EC2 instance
- [Updating](#updating): if you're updating your already running app

## Deploying 

Presently, these instructions describe how deploy a live streamlit app for quick testing with users.

The app will be accessible at `your-ip-address:8501`. 

For more mature prototypes, we can deploy using Nesta's domain (more instructions to follow).

### Setting up the EC2 instance

We can start testing using a t3a.small instance that's running Ubuntu. This will cost approximately $0.5 per day.

See the [pricing details here](https://aws.amazon.com/ec2/instance-types/t3/).

When you've started the instance using AWS console, make sure to also open the port 8501.

### Deploying the app

For quickly deploying a streamlit app, follow the instructions below.

Connect to your instance using ssh
```
ssh -i ~/nesta_keys/your-key.pem ubuntu@your-ec2-instance-ip-address
```

Clone this repo
```
git clone -b your-branch-name https://github.com/nestauk/dsp_nesta_brain
```

Navigate to the repo folder
```
cd dsp_nesta_brain
```

Install Python and curl
```
sudo apt update
sudo apt install python3 python3-pip -y
sudo apt install python3.11
sudo apt install curl build-essential -y
```

Install poetry for package management
```
curl -sSL https://install.python-poetry.org | python3 -
```

Amend your .bashrc file so that it can find poetry 
```
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc 
```

Reactivate your bash terminal
```
source ~/.bashrc
```

Check that poetry has been installed properly
```
poetry --version
```

Specify the python version that's used in this project
```
poetry env use python3.11
```

Initialise the python environment
```
poetry shell
```

Install dependencies
```
poetry install
```

Copy the lancedb database from your local machine (we should add also functionality to fetch it from S3)
```
scp -i ~/nesta_keys/your-key.pem -r retrieval/db/ccid_demo_db ubuntu@your-ec2-instance-ip-address:dsp_nesta_brain/retrieval/db/ccid_demo_db
```

Copy the .env file with keys
```
scp -i ~/nesta_keys/your-key.pem .env ubuntu@your-ec2-instance-ip-address:dsp_nesta_brain/.env
```

If your streamlit app has a password (recommended!) then copy the streamit secrets as well
```
scp -i ~/nesta_keys/your-key.pem -r .streamlit ubuntu@your-ec2-instance-ip-address:dsp_nesta_brain/.streamlit
```

Note: If you're deploying the app using caddy and a domain name, then you will need to change the DEPLOY_MODE in the config.py file to True, so that it redirects to the correct address after authentication.


And you should be all set to run the Streamlit app (use nohup to run it in the background)
```
nohup streamlit run app.py &
```

### Updating

If you have pushed some changes and wish to update, you can simply ssh into the instance, navigate to the repo folder and pull the newest changes.
Connect to your instance using ssh
```
ssh -i ~/nesta_keys/your-key.pem ubuntu@your-ec2-instance-ip-address
```

```
cd dsp_nesta_brain
git pull
```

Then identify the presently running streamlit process
```
ps aux | grep streamlit
```

You will see an output like `ubuntu streamlit-process-id ...` where `streamlit-process-id` is a number like 12345 - kill this process.
```
kill streamit-process-id
```

And restart the app
```
poetry shell
```

```
nohup streamit run app.py &
```

