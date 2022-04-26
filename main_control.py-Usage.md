### main\_control.py

This is the main python file that needs to be evoked. Before using this file, ensure that the Raspberry Pi and the Windows client PC are properly set up to communicate and capture data from the Shockline software. It takes in several command line arguments.&#x20;

* data_file
    * the location of the file on your pc where you want to store the data; this file _does not_ need to exist, but the file path must be valid
* num_antennae
    * the number of antenna measurement locations; this should be an integer
* exp_number
    * each transmit antenna location is one experiment; specify the experiment number here as an integer
* raspi_user
    * the user that is being logged into on the raspberry pi
* raspi_pwd _or_ raspi_key
    * only _one_ of these are needed; either enter the password or provide the path to the ssh-key; 

The arguments without a dashed line are positional, meaning they must be provided in the order shown. The arguments with two dashes (--) are optional but need to be specified when used. i.e. if we want to use the password option, we would type: `--raspi_pwd supersafepassword`. Examples of usage are shown below:

### Usage

```bash
python /path/to/main_control.py data_file num_antennae exp_number raspi_user raspi_hostname --raspi_pwd --raspi_key

###
python "C:\Users\ted\e50\main_control.py" "C:\Users\ted\e50\data.csv" 19 0 yagi e50 --raspi_pw supersecretpassword
```

![](https://github.com/tnowak22/e50/blob/testing/wiki/images/main_usage.PNG)