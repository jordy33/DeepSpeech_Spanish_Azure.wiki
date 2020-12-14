### AWS

AWS 

# Add the package repositories
```
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list

sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit
```
# Install Docker
```
sudo apt-get update

sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo apt-key fingerprint 0EBFCD88
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```
# Create Structure
```
cd /mnt
mkdir deepspeech
cd deepspeech/
mkdir checkpoints
mkdir data_original
mkdir data_prepared

sudo systemctl restart docker
```
# Install Requirements
```
sudo apt install unzip
sudo apt install make
sudo apt install make-guile

sudo usermod -aG docker wsgi
```

# Now Log out and login
# Install DeepSpeech Polyglot
```
git clone https://github.com/DanBmh/DeepSpeech.git
cd DeepSpeech && git checkout freezed_transfer && cd ..
cd DeepSpeech && make Dockerfile.train && cd ..
docker build -f DeepSpeech/Dockerfile.train -t mozilla_deepspeech DeepSpeech/
```
# Insert Data
```
git clone https://gitlab.com/Jaco-Assistant/deepspeech-polyglot.git
```
