## Browser Selection for the Application

You have the option to choose which browser the application will use. If no configuration is set, the application will open in your default browser.

To configure this option, simply edit the `.env` file located in the executable's directory within the `resources/app` folder.

To select the browser that will open the application, add the following line to the `.env` file:

- `BROWSER=chrome` -> Opens the URL in Google Chrome.
- `BROWSER=firefox` -> Opens the URL in Mozilla Firefox.
- `BROWSER=msedge` -> Opens the URL in Microsoft Edge.
- `BROWSER=safari` -> Opens the URL in Apple Safari.
- `BROWSER=opera` -> Opens the URL in Opera.
- `BROWSER=brave` -> Opens the URL in Brave.
- **DO NOT DEFINE THIS LINE** -> Opens the URL in the default browser.
