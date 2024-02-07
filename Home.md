Welcome to the Scheduler-Event wiki!

## Steps to run scheduler events:

1. Check scheduler status for particuler sites:
>> bench --site <site_name> doctor

![image](https://github.com/durve-greycube/Scheduler-Event/assets/155972304/9ebafc52-0224-4981-b84d-26ddc9e962ad)

2. If status is disable then enable scheduler
>> bench --site <site_name> enable-scheduler

or

>> bench --site <site_name> scheduler enable

3. Create new python file which has same path as hooks.py file and write your logic.
4. Go to hooks.py file and in scheduler_event make changes as per your requirement and give dotted path to particuler scheduler event. 
5. Now migrate your site.
>> bench --site <site_name> migrate

6. Execute scheduler event
>> bench --site <site_name> execute <dotted_path_of_event>

- To trigger scheduler event manually
>> bench --site <site_name> trigger-scheduler-event <event_name> 

