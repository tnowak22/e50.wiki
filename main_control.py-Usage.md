### main\_control.py

This is the main python file that needs to be evoked. Before using this file, ensure that the Raspberry Pi and the Windows client PC are properly set up to communicate and capture data from the Shockline software. It takes in several command line arguments.&#x20;

* data_file
    * the location of the file on your pc where you want to store the data; this file _does not_ need to exist, but the file path must be valid
* num_antennae
    * the number of antenna measurement locations; this should be an integer
* exp_number
    * each transmit antenna location is one experiment; specify the experiment number here as an integer
* rpi_user
    * the user that is being logged into on the raspberry pi (yagi)
* rpi_hostname
    * The hostname of the raspberry pi (e50)
* --rpi_pwd _or_ --ssh_key
    * only _one_ of these are needed; either enter the password or provide the path to the ssh-key; 

The arguments without a dashed line are positional, meaning they must be provided _in the order shown_. The arguments with two dashes (--) are optional but need to be specified when used. i.e. if we want to use the password option, we would type: `--rpi_pwd supersecretpassword`. If you are not familiar with ssh-keys, stick with the password option. There is a wiki page documenting the process to set up ssh-keys, and there are a myriad of in-depth guides that can be found online. However, for the operation of this script/ project, ssh-keys are not necessary. Examples of usage are shown below:

### Usage

```bash
python /path/to/main_control.py data_file num_antennae exp_number rpi_user rpi_hostname --rpi_pwd --ssh_key

###
python "C:\Users\ted\e50\main_control.py" "C:\Users\ted\e50\data.csv" 19 0 yagi e50 --rpi_pwd supersecretpassword
```

![](https://github.com/tnowak22/e50/blob/testing/wiki/images/main_usage.PNG)