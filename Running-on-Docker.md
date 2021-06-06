You can also run this script using docker. It's useful in case you don't want to
install all required dependencies manually (python etc.).

## Installing Docker
Install docker on your system from [here](https://docs.docker.com/get-docker/).

## Login
1. Create your personal access token from [here](https://github.com/settings/tokens/new?scopes=read:packages).
2. Change `<YOUR_TOKEN_FROM_STEP_3>` and `<GITHUB_USERNAME>` from the following script and run it.
   ```bash
   export PAT=<YOUR_TOKEN_FROM_STEP_3>
   echo $PAT | docker login docker.pkg.github.com -u <GITHUB_USERNAME> --password-stdin
   ```

## Running
- Use the following command to run it.
```bash
docker run --rm \
  -v $(pwd)/configs:/configs \
  -e "TZ=Asia/Kolkata" \ 
  -it \ # interactive
  docker.pkg.github.com/bombardier-gif/covid-vaccine-booking/cowin:latest [--config /configs/<file_name.json>] [--mobile <your_registered_mobile>] [--no-tty]
```
ℹ️ Windows Users, Please change `$(pwd)/configs` to your directory or use powershell.
- (Optional Pro-Tip) After your first run, replace `-it` with `-d` to run as daemon.
- For Docker on AWS, add `--network="host"` in docker run command. AWS Metadata service won't work without this.
