## File Structure

The current file structure of a fully setup STACK instance looks as follows:

    /stack
      /stack
        /out
          ...
        /twitter
          /error_inserted_tweets
            ...
          /error_tweets
            ...
          /insert_queue
            ...
          /raw_tweets
            ...
          /tweet_archive
            ...
          /logs
            ...
          __init__.py
          mongoBatchInsert.py
          platform.ini
          preprocess.py
          ThreadedCollector.py
          tweetprocessing.py
          tweetstream.py (deprecated)
        __init__.py
        controller.py
        db.py
      .gitignore
      __main__.py
      setup.py
      test.py
      requirements.txt
      README.md
      INSTALL.md
      LICENSE
      license.txt

The directories signaled with '...' include important log files that can be referenced by researchers. See below for details on each.

### stack/

This directory simply contains the setup.py and command line wrapper script __main__.py.

### stack/stack/

Contains the Controller and DB wrappers that interface between the user on the command line and the backend processes that collect and process data. Learn more in [Interacting w/ STACK](https://github.com/bitslabsyr/stack/wiki/Interacting-With-Stack).

### stack/stack/out

The 'out' directory contains our, in, and error output text files. Since STACK processes run as daemons, any information 'printed' to the console will be logged here. You can review console outputs and error messages for collectors, processors, and inserter processes via these files.

_Collector Outfile Naming Conventions_:

    [project_name]-[collector_name]-collector-[network]-[api]-in|out|err-[collector_id].txt

Ex.:

    test-testcollector-collector-twitter-track-in-1234.txt

WHERE

  * project_name - test
  * collector_name - testcollector
  * network - twitter
  * api - track
  * collector_id - 1234

_Processor/Inserter Outfile Naming Conventions:

    [project_name]-processor|inserter-[network]-in|out|err-[project_id].txt

Ex.:

    test-processor-twitter-out-1234.txt

WHERE

  * project_name - test
  * network - twitter
  * project_id - 1234

### stack/stack/twitter

This directory contains the scripts called by collectors, processors, and inserters for the Twitter module when scraping from the Streaming API.

### stack/stack/twitter/logs

The 'logs' directory contains log files for all Twitter collection, processing, and insertion processes. The information contained here and naming conventions are very similar to the information logged in the '/stack/stack/out' directory detailed above.

_Collector Outfile Naming Conventions_:

    [project_name]-[collector_name]-[api]-collector-log-[collector_id].log

Ex.:

    test-testcollector-track-collector-log-1234.log

WHERE

  * project_name - test
  * collector_name - testcollector
  * api - track
  * collector_id - 1234

_Processor/Inserter Outfile Naming Conventions:

    [project_name]-processor|inserter-log-[project_id].log

Ex.:

    test-processor-log-1234.log

WHERE

  * project_name - test
  * project_id - 1234

### stack/stack/twitter/insert_queue, /raw_tweets, /tweet_archive

These three directories store raw data files during collection, post collection, and prior to insertion. Each account and/or collector has their own unique directory. Thus, similar to the unique file naming conventions, there are unique directory naming conventions in place here as well (see below).

#### /raw_tweets
Stores all raw data files during the collection process. Once processed, these files are deleted and moved to the '/tweet_archive' directory.

_Directory Naming Convention_:

    /raw_tweets_[project_id]

Ex.:

    /raw_tweets_1234

_Raw Tweet File Naming Convention_:

    [yyyymmdd]-[hour]-[collector_name]-[project_id]-[collector_id]-tweets_out.json

Ex.:

    20150101-15-test-1234-4567-tweets_out.json

WHERE

  * date - 1/1/2014
  * hour - 3 PM (15h)
  * collector_name - test
  * project_id - 1234
  * collector_id - 4567

#### /tweet_archive & /insert_queue

The '/tweet_archive' directory contains raw data files that have been processed. These files are stored permanently, even after insertion. In turn, the '/insert_queue' directory contains files only when waiting to be inserted; they are deleted upon insertion. The naming conventions for both are the same.

_Directory Naming Convention_:

    /tweet_archive_[project_id]
    OR
    /insert_queue_[project_id]

_Processed Tweet File Naming Convention_:

    [yyyymmdd]-[hour]-[collector_name]-[project_id]-[collector_id]-tweets_out_processed.json

Ex.:

    20150101-15-test-1234-4567-tweets_out_processed.json

WHERE

  * date - 1/1/2014
  * hour - 3 PM (15h)
  * collector_name - test
  * project_id - 1234
  * collector_id - 4567

### stack/stack/twitter/error_inserted_tweets, /error_tweets

These two directories are used to store any tweets that could not be processed ('/error_tweets') or inserted into the MongoDB data storage database ('/error_inserted_tweets').

_Error File Naming Convention_:

    error_tweet-[project_name]-[project_id].txt
    OR
    error_inserted_tweet-[project_name]-[project_id].txt

Ex.:

    error_tweet-test-1234.txt

WHERE

  * project_name - test
  * project_id - 1234

## Debugging

TODO
