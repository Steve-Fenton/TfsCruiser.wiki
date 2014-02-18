The Build Status Monitor connects up to your TFS API and grabs a list of builds that have happened recently. This lets you spot broken builds quickly - especially if you beam it up on a wall using a projector or a big screen.

There are only three things to configure and only one of these things MUST be configured.

The `TfsServerAddress` must be changed to your TFS server. Otherwise you won't get any data. The `MaxDaysToDisplay` is set to 4, but you can show older builds by increasing this number, or show less by decreasing it. The `MaxRunsToDisplay` affects the small history list shown against each build. You may choose 1 (just the latest) or any number you like, although the more you show the busier it all looks.

    <add key="TfsServerAddress" value="http://BUILD-SERVER:8080/tfs/"/>
    <add key="MaxDaysToDisplay" value="4"/>
    <add key="MaxRunsToDisplay" value="11"/>
