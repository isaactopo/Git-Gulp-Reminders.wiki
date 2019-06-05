### Node +npm

##### Check version

    ➡ node -v
    ➡ npm -v

##### Update Node:

Download from:<https://nodejs.org/en/download/>

##### Update npm

    ➡ sudo npm install npm@latest -g

* * *

Leap Bootstrap Theme by Medium Rare

### Where are the docs?

-   Formal documentation is located at <http://leap.mediumra.re/documentation/index.html> - accessible from the **Documentation** link on most demo pages.
-   You can find lists of the styled components at pages/components-leap.html and pages/components-bootstrap.html

### Getting Set Up (optional)

Setup instructions are located in the docs mentioned above.

The short version:

    ➡ npm install -g gulp-cli
    ➡ npm install
    ➡ gulp

**Si hi ha problemes amb npm install:**

> On npm install: Unhandled rejection Error: EACCES: permission denied

	➡ sudo chown -R $USER:$GROUP ~/.npm
    ➡ sudo chown -R $USER:$GROUP ~/.config