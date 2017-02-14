To Whom does it concern,

The code runs on AutoIt, CheatEngine and the Chrome Version of IQOption.

The way it is setup uses CheatEngine to search for the string '\"EURUSD\",\"value\"' at the chrome address, you have to narrow it down to figure out which is the correct address. This is basically a single value which autoit reads to determine the current price. 

These values are $SearchString and $pid

Every 0.2 seconds, it queries the local system clock and if the time or value of the EURUSD has changed, record the new value as a tick.

I "replotted" the graphs using SMA and Bolliger bands using the definitions taken from Wikipedia.

$BidAmountArray[20] = [1.14,2.43,5.19,11.08,23.67,50.57,108.04,230.80,400,1,1,1,1,1,1,1,1,1] is basically a martingale betting system.

The code worked decently, making me around $100 from a starting "freeplay of $10", I didn't have the guts to throw in more money as there was a couple of "bad" runs which happened when I was not on RealMoneyMode.

Bad things that happened.
Calculation of timings are slightly off as IQOption is around 4 seconds behind my system clock, I couldn't find a way to sync it up causing some bad bets.
There's no way to determine what is going on the screen as I do not read the screen at all, an improvement would be to implement a "looks like it" image identification to verify the buttons that you are clicking.
http://www.hackerfactor.com/blog/?/archives/432-Looks-Like-It.html.

If I had the choice to redo the thing, I would do it in python3 as they have better packages such as windll and having the ability to remotely stop / start the bot.
python3, along with the LeapDroid Emulator and a memory reading class as the mobile version of IQOption seems easier to bot in.