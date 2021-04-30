# Architecture

The challenge we are working to solve with this implementation is the one of scaling and design. We are working this challenge by going from the bottom up, seeing what works, and what does not work at the local user level. Then we move up the scale chain, going to the regional, country, and world levels. Scaling up and consolidating the data as we go along. Then, finally we reverse the process. We find what is the minimal amount of data needed from the parent server to create a new server at regional, country, or local level.

## Worldwide Servers (Grandparent)
Located in the cloud containing complete sets of all data.

## Regional or Country Servers (Parent)
Located in the cloud localized for the regions or country that they serve.

## Local Servers (Child)
Localized servers from the country level downward minimizing data exposure. 