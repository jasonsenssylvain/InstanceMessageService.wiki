Welcome to the InstanceMessageService wiki!

### changelog 2016-02-17

add event model to handle add friend request;
change user service: 
* when user wanna add friend, should add the event to eventDAO, instead of marking them as friend
* add approve add friend request api