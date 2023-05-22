The Bot.py file contains the core functions of your chatbot. Here's a brief overview of the key functions and their roles:

start_NLCM_timer: This asynchronous function starts a timer that tracks the time passed since the last message. If 60 seconds pass without a new message, it calls the run_NLCM function. It also prints a message every 10 seconds to indicate how much time is left before run_NLCM is called.

print_loginMSG: This function prints a login message when the bot logs into Discord. It also displays the bot's current access permissions (terminal, internet, Discord API) and whether debug mode is enabled.

on_ready: This event function is called when the bot has successfully connected to Discord. It calls print_loginMSG to print the login message, and if internet access is enabled, it starts the Chrome browser. It also starts the start_NLCM_timer function.

on_message: This event function is called when a message is received. It ignores messages from the bot itself. For messages from other users, it updates the last message time, last channel, and last message author in the bot's state. It also initializes the user's memory if it doesn't exist and updates the conversation log for the channel. It then calls the handle_message function to process the message.

handle_message: This asynchronous function processes incoming messages. It ignores messages from the bot itself. For messages from other users, it calls process_message to process the message and update the conversation log and knowledge log. It then generates a response using the OpenAI API and handles the response, which may involve sending multiple messages.