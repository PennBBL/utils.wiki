# Motivation:  

This wiki details a brief explanation of what a cron job is, how to set one up, and includes an example of a cron job set up to run dicom2nifti.py every night. 

# Overview:  

* The software utility Cron is a time-based job scheduler in Unix-like computer operating systems. People who set up and maintain software environments use cron to schedule jobs (commands or shell scripts) to run periodically at fixed times, dates, or intervals. 
* Fun fact: The origin of the name cron is said to be from the Greek word for time, χρόνος (chronos) 
* Cron is driven by a crontab (cron table) file, which is a configuration file that specifies shell commands to run periodically on a given schedule. 
* Each line of a crontab file represents a job, and is composed of a CRON expression, followed by a shell command to execute the job you wish to run at the specified time interval.  

# Syntax:  

The cronjob should be in the following format (all fields listed below are required):  

`MINUTE HOUR DAYOFMONTH MONTH DAYOFWEEK COMMAND`  

**Fields**:  

* **MINUTE** = the minute of the hour (options: 0-59)   
* **HOUR** = the hour of the day (options: 0-23)  
* **DAYOFMONTH** = the day of the month (options: 1-31)  
* **MONTH** = the month of the year (options: 1-12 or JAN-DEC)    
* **DAYOFWEEK** = the day of the week (options: 0-6 or SUN-SAT)   
* **COMMAND** = the command you wish to run    

**Allowable Special Characters:** 

* *       signifies "every" or "any"  (i.e. every day of the week)  
* ,       allows you to specify multiple options (i.e. 1,3,5 could mean January,March,June)  
* -       allows you to specify multiple options (i.e. 1-5 could mean January through June)  
* */#     allows you to run a job at an interval (i.e. */5 could mean run the job every 5 hours)  

**Examples:**  

* Run COMMAND at 8:01 pm every February 1st regardless of day of the week   
`1 20 1 2 * COMMAND`  
 
* Run COMMAND every Monday through Friday at 5:00 am regardless of day of the month or month   
`0 5 * * 1-5 COMMAND`  

* Run COMMAND only Monday and Friday at 5:00 am in January regardless of day of the month  
`0 5 * JAN 1,5 COMMAND`  

* Run COMMAND every 5 hours regardless of day of the month, month, or day of the week   
`0 */5 * * * COMMAND`

# Useful Commands:  

* **crontab -l**    will show you all the cronjobs you have running on a certain machine
* **crontab -e**    will let you edit the list of cronjobs you have set up (in the text editor vi)  
* **/etc/cron.allow**  If this file exists, it must contain your username for you to use cron jobs  
* **/etc/cron.deny** If the cron.allow file does not exist but the /etc/cron.deny file does exist then, to use cron jobs, you must not be listed in the /etc/cron.deny file  
* You can also add something like ">> /import/monstrum/some/text/file.txt" after your scripts so that it will write any output to a file.
* Since you are running your script as a scheduled task, there will be nobody there to view its output. By default, cron will send any output from the script in an email to you, if it knows your email address. 
* **MAILTO=email@example.com** will have the cronjob e-mail you output from the script to the e-mail you specify
* **MAILTO=""**  will stop the cronjob from sending you output e-mails
* **>/dev/null** sending your script to this command will silence all "normal" output from the script and only send you error messages

For more information and more advanced cronjob implementation tips see [http://www.thegeekstuff.com/2009/06/15-practical-crontab-examples/](http://www.thegeekstuff.com/2009/06/15-practical-crontab-examples/)

# **Notes:**
* crontabs are machine specific, so if you set it up on leonardo, you'll need to log back into leonardo to edit it
* The HOUR field is based on a 24-hour time system (i.e. 8:00 am = 8 but 8:00 pm = 20)  
* Be very careful not to use the wildcard * inappropriately, you could set it to run every minute of every hour and bring the systems down  

***

# Steps (Example):  

1) 

2)  


