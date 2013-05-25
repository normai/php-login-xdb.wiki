Gentlemen, as this has been a big topic, and there's still no real answer to this, I would like to introduce this wiki page. Feel free to post/change whatever you like, the goal is to find an answer to the question:

**Which hashing & sorting algorithm should be used in the script ?**

A little keynote: *As this project gets more attention than i ever thought, there's some kind of responsibility NOT TO DELIVER insecure stuff.*

According to the [PHP's crypt() doc page](http://php.net/manual/en/function.crypt.php) CRYPT_BLOWFISH uses 22 char salt and generates a 60 char hash, and CRYPT_SHA512 uses a 16 char salt and generates a 118 char hash. Both algorithms have changeable cost factors (that allow to change to "intensity" of the hashing/salting function, useful when technology becomes stronger and servers/crackers have more power), so at first view, SHA512 looks stronger (because longer).

I have asked this on stackoverflow - but as usually - the question has been closed, because of "off topic". Yeah, sure. [link](http://stackoverflow.com/questions/16726347/official-statement-on-php-net-crypt-blowfish-is-strongest-hash-algorithm-wh)

A similar question, with 90+ upvotes and answers with nearly 150 upvotes [here](http://stackoverflow.com/questions/1561174/sha512-vs-blowfish-and-bcrypt), has also been closed due to "not constructive". Seriously, what the hell is wrong with those people ?

##TODO:##

1. make the (excellent) benchmarks, posted by LexLythius in the first stackoverflow link, again, reproduceable and publish the results.

2. contact several security experts and get statements on "which hash/salt algorithm should we use ?". 

##Benchmarks##
