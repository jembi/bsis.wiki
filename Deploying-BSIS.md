**N.B.** The commands below should *not* be run as root or with sudo. They should be run as a user who is a sudoer. At some point you might be prompted for your password or GitHub credentials.

## Known Issues

The scripts may fail if the server that they are running on does not have enough memory. The Grunt and Maven builds are the steps which require the most memory. 2GB should be sufficient, but depending on what else is running you may need more than this. If you have less than 2GB you may need to set up swap https://www.digitalocean.com/community/tutorials/how-to-add-swap-on-ubuntu-14-04.

If you have already set up Tomcat and deployed BSIS you will need to remove the existing BSIS webapp from the Tomcat webapps directory. You can do this by running `rm -r /var/lib/tomcat7/webapps/bsis*`.

It is possible that Tomcat might hang during startup due to a lack of entropy in the system. If you run into this issue you can generate entropy by running the following commands:
```bash
sudo apt-get install rng-tools
sudo rngd -r /dev/urandom
```

## Set up BSIS

### Download and run the script to provision the BSIS backend

```bash
# Download
curl -sL https://raw.githubusercontent.com/jembi/bsis/master/infrastructure/deployment/env/provision.sh > provision-backend.sh
# Run
bash provision-backend.sh
```

### Download and run the script to provision the BSIS frontend

```bash
# Download
curl -sL https://raw.githubusercontent.com/jembi/bsis-frontend/master/infrastructure/deployment/env/provision.sh?token=AAHFepQ_jeoSHnZD5bV-7Rw1XfgI3MkWks5WJ0-LwA== > provision-frontend.sh
# Run
bash provision-frontend.sh
```

### Configure server settings

Edit the config file and change the `apiHost` from `localhost` to the VM's IP address:
```bash
nano /opt/bsis-frontend/app/config/config.json
```

Exit nano with ctrl+x

### Update the frontend

```bash
# Download the update script
curl -sL https://raw.githubusercontent.com/jembi/bsis-frontend/master/infrastructure/deployment/env/update.sh?token=AAHFerQ6QPuY5xKwebJWvcGz3WcHF6fmks5WJ0-QwA== > update-frontend.sh
# Run
bash update-frontend.sh
```

## Update the deployed BSIS versions

Updating BSIS can be done by rerunning the setup steps above. The update scripts are just the same as the provision scripts with some commands removed so that they run faster for convenience.

### Update the frontend

Run the update script which was downloaded as part of the setup steps above:
```bash
bash update-frontend.sh
```

If you want to deploy a different branch you can pass the branch name as the first parameter to the script e.g. `bash update-frontend.sh my-branch`.

### Update the backend

```bash
# Download the update script
curl -sL https://raw.githubusercontent.com/jembi/bsis/master/infrastructure/deployment/env/update.sh > update-backend.sh
# Run
bash update-backend.sh
```

If you want to deploy a different branch you can pass the branch name as the first parameter to the script e.g. `bash update-backend.sh my-branch`.