When adding a command there are a few steps you need to go through.

# Creating the command class
- Create a class that extends `NsfwCommand` in `commands/nsfw` and fill in the required attributes
The `name` required.
- The URL is needed if the command actually needs to fetch posts from an API

# Adding the command to the bot
- In `commands/nsfw/_setup.py`, add the command

# Custom fetcher (optional)
The default post fetching behavior is defined in `posts/json_post_fetcher.py` and `posts/xml_post_fetcher.py`.
If your command needs to fetch posts in a different way, you should create a custom class that extends `PostFetcher` in `posts/fetcher`.

