# Motivation:  

This wiki details a brief explanation of what a cron job is, how to set one up, and includes an example of a cron job set up to run dicom2nifti.py every night. 

# Overview:  

* The software utility Cron is a time-based job scheduler in Unix-like computer operating systems. People who set up and maintain software environments use cron to schedule jobs (commands or shell scripts) to run periodically at fixed times, dates, or intervals. 
* Fun fact: The origin of the name cron is from the Greek word for time, χρόνος (chronos) 
* Cron is driven by a crontab (cron table) file, which is a configuration file that specifies shell commands to run periodically on a given schedule. 
* Each line of a crontab file represents a job, and is composed of a CRON expression, followed by a shell command to execute the job you wish to run at the specified time interval.  

# Syntax:  

The crontab file should be in the following format:  

`MINUTE HOUR DAYOFMONTH MONTH DAYOFWEEK COMMAND`  





# Useful Commands:  

* **crontab -l**    will show you all the cronjobs you have running on a certain machine
* **crontab -e**    will let you edit the list of cronjobs you have set up (in the text editor vi)  
* **/etc/cron.allow**  If this file exists, it must contain your username for you to use cron jobs  
* **/etc/cron.deny** If the cron.allow file does not exist but the /etc/cron.deny file does exist then, to use cron jobs, you must not be listed in the /etc/cron.deny file  

For more information and more advanced cronjob implementation tips see [http://www.thegeekstuff.com/2009/06/15-practical-crontab-examples/](http://www.thegeekstuff.com/2009/06/15-practical-crontab-examples/)


***

# Steps (Example):  

1) 

2)  


