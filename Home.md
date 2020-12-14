### AWS

### Install Ndivia Drivers and Cuda
```
# Add NVIDIA package repositories
sudo apt update
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/cuda-repo-ubuntu1804_10.1.243-1_amd64.deb
sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/7fa2af80.pub
sudo dpkg -i cuda-repo-ubuntu1804_10.1.243-1_amd64.deb
sudo apt-get update
wget http://developer.download.nvidia.com/compute/machine-learning/repos/ubuntu1804/x86_64/nvidia-machine-learning-repo-ubuntu1804_1.0.0-1_amd64.deb
sudo apt install ./nvidia-machine-learning-repo-ubuntu1804_1.0.0-1_amd64.deb
sudo apt-get update

# Install development and runtime libraries (~4GB)
sudo apt-get install --no-install-recommends \
    cuda-10-1 \
    libcudnn7=7.6.5.32-1+cuda10.1  \
    libcudnn7-dev=7.6.5.32-1+cuda10.1
```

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

sudo usermod -aG docker wsgi
git clone https://github.com/DanBmh/DeepSpeech.git
sudo usermod -aG docker wsgi
# logout from wm and loggin again
# Clone repository
```
git clone https://github.com/DanBmh/DeepSpeech.git
cd DeepSpeech && git checkout freezed_transfer && cd ..
cd DeepSpeech && make Dockerfile.train && cd ..
docker build -f DeepSpeech/Dockerfile.train -t mozilla_deepspeech DeepSpeech/
git clone https://gitlab.com/Jaco-Assistant/deepspeech-polyglot.git
docker build -t deepspeech_polyglot deepspeech-polyglot/
./deepspeech-polyglot/run_container.sh
```
# Execute container
```
screen
./deepspeech-polyglot/run_container.sh
```
# To Detach
```
ctrl-a d
```
# or kill
```
ctrl-a k
```
# Fix Errors
```
vim /usr/local/lib/python3.6/dist-packages/pget/__init__.py
```
# add comment top of file
```
vim /usr/local/lib/python3.6/dist-packages/pget/down.py
```
# line 115 fix print add parenthesis

### Fix Language
```
export LANGUAGE="es"
```
#If you want to download the prepared data set go to build model

# Download raw datase to the data_original folder
# Download common voice dataset
```
python3 /DeepSpeech/deepspeech-polyglot/preprocessing/download_data.py --language "${LANGUAGE}" --target_path "/DeepSpeech/data_original/${LANGUAGE}/" --common_voice
```
### Records: 381,507

### Download dataset common voice single word
```
python3 /DeepSpeech/deepspeech-polyglot/corpora/get_datasets.py "/DeepSpeech/data_original/es/" --cv_singleword
```
# Convert mp3 to WAV common voice
```
python3 /DeepSpeech/deepspeech-polyglot/preprocessing/prepare_data.py --common_voice /DeepSpeech/data_original/${LANGUAGE}/common_voice/${LANGUAGE}/ /DeepSpeech/data_prepared/${LANGUAGE}/common_voice/
```
# Result 343,453

# Comvert mp3 to WAV single word
```
python3 /DeepSpeech/deepspeech-polyglot/preprocessing/prepare_data.py --common_voice /DeepSpeech/data_original/${LANGUAGE}/cv-corpus-5-singleword/${LANGUAGE}/ /DeepSpeech/data_prepared/${LANGUAGE}/cv_singleword/
```
# Result 62,822

#ls /DeepSpeech/data_original/es/common_voice/es/clips/common_voice_es_20766131.mp3
#rm -fr /DeepSpeech/data_original/es/common_voice/es/clips/*.mp3

#Combine datasets
```
python3 /DeepSpeech/deepspeech-polyglot/preprocessing/combine_datasets.py /DeepSpeech/data_prepared/es --common_voice
```
# Download from Kaggle
```
pip install kaggle
export KAGGLE_USERNAME=jordy33
export KAGGLE_KEY=12d093273f988bffb7d4643443105c37
```
# In the terminal type
```
kaggle datasets download -d bryanpark/spanish-single-speaker-speech-dataset
```
# move zip and unzip inls to /DeepSpeech/data_prepared/es/css_ten
```
python3 /DeepSpeech/deepspeech-polyglot/preprocessing/prepare_data.py --css_ten /DeepSpeech/data_original/${LANGUAGE}/css_ten/ /DeepSpeech/data_prepared/${LANGUAGE}/css_ten/
```
# Download Maillabs --> Data Original
```
python3 /DeepSpeech/deepspeech-polyglot/preprocessing/download_data.py --language "${LANGUAGE}" --target_path "/DeepSpeech/data_original/${LANGUAGE}/" --mailabs
```
# Prepeare Maillabs --> Data Prepared
```
python3 /DeepSpeech/deepspeech-polyglot/preprocessing/prepare_data.py --mailabs /DeepSpeech/data_original/${LANGUAGE}/mailabs/ /DeepSpeech/data_prepared/${LANGUAGE}/mailabs/
/DeepSpeech/data_original/es/mailabs/by_book/female/karen_savage/angelina/wav
````
# combine specific train.csv files:
```
python3 /DeepSpeech/deepspeech-polyglot/preprocessing/combine_datasets.py /DeepSpeech/data_prepared/es/ --files_output /DeepSpeech/data_prepared/es/voxforge/train.csv --files "/DeepSpeech/data_prepared/es/common_voice/train.csv /DeepSpeech/data_prepared/es/mailabs/train.csv /DeepSpeech/data_prepared/es/cv_singleword/train.csv /DeepSpeech/data_prepared/es/css_ten/train.csv"
```
# combine specific test.csv files:
```
python3 /DeepSpeech/deepspeech-polyglot/preprocessing/combine_datasets.py /DeepSpeech/data_prepared/es/ --files_output /DeepSpeech/data_prepared/es/voxforge/test.csv --files "/DeepSpeech/data_prepared/es/common_voice/test.csv /DeepSpeech/data_prepared/es/mailabs/test.csv /DeepSpeech/data_prepared/es/cv_singleword/test.csv /DeepSpeech/data_prepared/es/css_ten/test.csv"
```
# combine specific dev.csv files:
```
python3 /DeepSpeech/deepspeech-polyglot/preprocessing/combine_datasets.py /DeepSpeech/data_prepared/es/ --files_output /DeepSpeech/data_prepared/es/voxforge/dev.csv --files "/DeepSpeech/data_prepared/es/common_voice/dev.csv /DeepSpeech/data_prepared/es/mailabs/dev.csv /DeepSpeech/data_prepared/es/cv_singleword/dev.csv /DeepSpeech/data_prepared/es/css_ten/dev.csv"
```

# To shuffle and replace non alphabet characters and clean the files run (repeat for all 3 csv files):
```
python3 /DeepSpeech/deepspeech-polyglot/preprocessing/dataset_operations.py /DeepSpeech/data_prepared/${LANGUAGE}/voxforge/train.csv /DeepSpeech/data_prepared/${LANGUAGE}/voxforge/train_azce.csv --replace --shuffle --clean --exclude
python3 /DeepSpeech/deepspeech-polyglot/preprocessing/dataset_operations.py /DeepSpeech/data_prepared/${LANGUAGE}/voxforge/dev.csv /DeepSpeech/data_prepared/${LANGUAGE}/voxforge/dev_azce.csv --replace --shuffle --clean --exclude
python3 /DeepSpeech/deepspeech-polyglot/preprocessing/dataset_operations.py /DeepSpeech/data_prepared/${LANGUAGE}/voxforge/test.csv /DeepSpeech/data_prepared/${LANGUAGE}/voxforge/test_azce.csv --replace --shuffle --clean --exclude
```
#create subdirectories
```
mkdir data_original/texts/ && mkdir data_original/texts/${LANGUAGE}/
mkdir data_prepared/texts/ && mkdir data_prepared/texts/${LANGUAGE}/
cd data_original/texts/${LANGUAGE}/
```
# German or French or Spanish
```
wget "https://www.statmt.org/wmt13/training-monolingual-nc-v8.tgz" -O news-commentary.tgz
tar zxvf news-commentary.tgz && mv training/news-commentary-v8.${LANGUAGE} news-commentary-v8.${LANGUAGE}
rm news-commentary.tgz && rm -r training/
wget "https://www.statmt.org/wmt13/training-monolingual-europarl-v7.tgz" -O europarl.tgz
tar zxvf europarl.tgz && mv training/europarl-v7.${LANGUAGE} europarl-v7.${LANGUAGE}
rm europarl.tgz && rm -r training/
# If you have enough space you can also download the other years (2007-2011)
wget "https://www.statmt.org/wmt13/training-monolingual-news-2012.tgz" -O news-2012.tgz
tar zxvf news-2012.tgz && mv training-monolingual/news.2012.${LANGUAGE}.shuffled news.2012.${LANGUAGE}
rm news-2012.tgz && rm -r training-monolingual/
```
# Collect and normalize the sentences
```
python3 /DeepSpeech/deepspeech-polyglot/preprocessing/prepare_vocab.py /DeepSpeech/data_prepared/texts/${LANGUAGE}/clean_vocab.txt \
    --source_dir /DeepSpeech/data_original/texts/${LANGUAGE}/ --training_csv /DeepSpeech/data_prepared/${LANGUAGE}/voxforge/train.csv
```
# Generate scorer (Run in container):
```
python3 /DeepSpeech/data/lm/generate_lm.py --input_txt /DeepSpeech/data_prepared/texts/${LANGUAGE}/clean_vocab.txt --output_dir /DeepSpeech/data_prepared/texts/${LANGUAGE}/ \
    --top_k 500000 --kenlm_bins /DeepSpeech/native_client/kenlm/build/bin/ --arpa_order 5 --max_arpa_memory "85%" --arpa_prune "0|0|1" --binary_a_bits 255 --binary_q_bits 8 --binary_type trie --discount_fallback

/DeepSpeech/data/lm/generate_scorer_package --alphabet /DeepSpeech/deepspeech-polyglot/data/alphabet_${LANGUAGE}.txt --lm /DeepSpeech/data_prepared/texts/${LANGUAGE}/lm.binary \
    --vocab /DeepSpeech/data_prepared/texts/${LANGUAGE}/vocab-500000.txt --package /DeepSpeech/data_prepared/texts/${LANGUAGE}/kenlm_${LANGUAGE}.scorer --default_alpha 0.749166959347089 --default_beta 1.6627453128820517
```
# Train
```
/bin/bash /DeepSpeech/deepspeech-polyglot/training/train.sh /DeepSpeech/checkpoints/es/voxforge/ /DeepSpeech/data_prepared/es/voxforge/train_azce.csv /DeepSpeech/data_prepared/es/voxforge/dev_azce.csv /DeepSpeech/data_prepared/es/voxforge/test_azce.csv 1 /DeepSpeech/checkpoints/deepspeech-0.8.1-checkpoint/
```