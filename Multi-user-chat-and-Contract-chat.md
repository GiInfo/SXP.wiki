# What we had

The users had the opportunity to exchange messages in the current version of SXP. But this was limited to
a 2-users chat. This can be troublesome if we are trying to agree on a n-user contract, we would have to chat individually with each one of the parties. 

# What we did

We created the possibility for users to create a n-users chat where everyone can talk and discuss without the need
to have individually chats to convey general information.

Besides this, we created the possibility for a given user to start a chat related to a given contract. So each contract has its own specific chat common to all users.

To achieve this we changed the Message Entity and added an uuid to represent a chat.
By doing this we upgraded the abstract representation of a message to include a way to represent each conversation whilst maintaining an uuid for each individually message.

Another change was to go from a simple receiver champs to a receivers array. Because we have to actually send each individually message to all the members of a chat, this is the easiest way to do so. All 2-users chats will also have this even though they only contain the current user and the only other member of the chat.
 
