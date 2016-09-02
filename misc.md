# Electronics

Finding parts:

<http://www.ladyada.net/library/procure/partsdistributors.html>

# Quick web server using Python

The samples below will open a web server at the current directory on port 8000

Python 2:
```
python -m SimpleHTTPServer 8000
```


Python 3:
```
python3 -m http.server 8000
```


# Confluence in Docker

Conflucence in Docker:

from:  https://hub.docker.com/r/atlassian/confluence-server/
docker run -v /data/your-confluence-home:/var/atlassian/application-data/confluence --name="confluence" -d -p 8090:8090 atlassian/confluence-server

My edited version:
docker run -v c:/temp/confluence:/var/atlassian/application-data/confluence --name="confluence" -d -p 8090:8090 atlassian/confluence-server


```
PS C:\Users\jmaxton> docker run -v c:/temp/confluence:/var/atlassian/application-data/confluence --name="confluence" -d -p 8090:8090 atlassian/confluence-server
Unable to find image 'atlassian/confluence-server:latest' locally
latest: Pulling from atlassian/confluence-server

357ea8c3d80b: Already exists
52befadefd24: Already exists
42f3df327392: Pull complete
3decae4e9763: Pull complete
0a60a7e0c31d: Pull complete
b42727ba883d: Pull complete
98299a24213c: Pull complete
676c621c64a7: Pull complete
Digest: sha256:476fb15e76084a585675c3cdc44791eea201e1dbd1cd1d1ea0fbc776ef7c0012
Status: Downloaded newer image for atlassian/confluence-server:latest
70d3f1497ef8b1247da46615235525f606605a8df081221e2e0c9a52d67241aa
PS C:\Users\jmaxton>
```
