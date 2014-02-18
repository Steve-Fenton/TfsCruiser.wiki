Rotisserie is a stand alone HTML page that can cycle through a list of URLs to be displayed.

This page can be used as your main information radiator, and within it you can add links to your TFS Cruiser build status page, your server status page, your web stats and any other page you can access on the web, like Emergency Kittens.

All you need in order to use Rotisserie is the [Rotisserie viewer.html page](https://github.com/Steve-Fenton/TfsCruiser/blob/master/TfsCruiser/viewer.html). There are no additional files or images required by this page.

To add URLs, just update the list of Pages, which look like this...

`    // Just add URLs here
    var pages = [
        new Page('http://YourTfsCruiserUrl/'),
        new Page('http://YourBlogAddress/'),
        new Page('http://emergencykitten.com/')
    ];`