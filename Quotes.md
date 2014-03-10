Quotes is a stand alone HTML page that displays a random quote (you can pop it inside of [Rotisserie](https://github.com/Steve-Fenton/TfsCruiser/wiki/Rotisserie) to cycle through random quotes).

All you need in order to use Quotes is the [quotes.html page](https://github.com/Steve-Fenton/TfsCruiser/blob/master/TfsCruiser/quotes.html). There are no additional files or images required by this page.

To add Quotes, just update the list of Pages, which look like this...

    // Just add Quotes here
    var quotes = [
        new Quote('Steve', 'I once said something profound, but never wrote it down.'),
        new Quote('Dan', 'Pass me the sugar.'),
        new Quote('Martin', 'The mistake was funnier than the joke.')
    ];