# Welcome to the FeedSpora wiki!
FeedSpora parses RSS and/or Atom streams and posts these items to one or more of your favorite social media outlets:
* Facebook
* Twitter
* LinkedIn
* Diaspora
* WordPress
* Mastodon
* Shaarli
There are several options available to customize the posted content to your individual needs.

***

# Installation/Execution (Docker)
The easiest way to install FeedSpora is using Docker, but that also requires that your computer supports Docker, of course.  Assuming this is true, the procedure is:
1. Install Docker and confirm it is working correctly
2. Clone the FeedSpora source into a suitable directory
3. Build the Docker image (from within the FeedSpora directory) by executing `docker build -t feedspora .`
4. Create a directory somewhere on your computer where the FeedSpora data will reside (such as `/data/feedspora`) with a `media` subdirectory (e.g. `mkdir -p /data/feedspora/media`)
5. Create a `feedspora.yml` file in the FeedSpora data directory (refer to the **Configuration File** section below)
6. Run the FeedSpora Docker container by executing `docker run --volume=/data/feedspora:/data feedspora`
