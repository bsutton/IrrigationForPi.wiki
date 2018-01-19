This page describes the basic requirements to create a Progressive Web App for vaadin.

IrrigationForPi (aka Pi-gation) is a full PWA application and you can use it as a reference.
This guide highlights the pieces that make pi-gation a PWA.

PWAs work on all modern mobile devices including iOS although at this point in time you can't install the app to the iOS home screen. Apple currently have ServiceWorkers in preview.

I gleaned a good deal of this information from the Blog by AMahdy AbdElAziz which you can reference here:

https://vaadin.com/blog/progressive-web-apps-in-java

Progressive web apps target mobile devices and allow you to launch you web app from a mobile devices home screen, it then looks like a native app !!

Requirements:
* manifest.json
* ServiceWorker.js
* ProgressiveApp.js
* View Port meta tag
* Servlet to inject headers and links/meta tags required for PWA.
* One 192x192 icon (png) for the home screen.
* Splash Screen icon at least 512x512
* Mobile friendly Styles
* SSL cert for your site.
* Add your PWA to your mobile home screen

Manifest.json
=============
`/src/main/webapp/VAADIN/manifest.json`

This is the progressive web apps manifest and essentially the bit that tells chrome this is a PWA.

```

{
	"short_name": "Your App Short Name",
	"name": "Your apps full name",
	"display": "standalone",
	"start_url": "/yourservletcontext",
	"theme_color": "#404549",
	"background_color": "#34373b",
	"orientation": "portrait",
	
	"icons": [
		{
			"src": "/yourservletcontext/VAADIN/themes/mytheme/images/home-screen-192x192.png",
			"sizes": "192x192",
			"type": "image/png"
		},
		{
			"src": "/yourservletcontext/VAADIN/themes/mytheme/images/splash-screen-512x512.png",
			"sizes": "512x512",
			"type": "image/png"
		}
	]
}
```

ServiceWorker
=============
`/src/resources/ServiceWorker.js`

The ServiceWorker.js is a 'background' service that runs in the browser. Google 'sw.js for chrome pwa'.
The ServiceWorker.js MUST reside in the root (/) folder of your webapp. For a maven project place it in


```
var CACHE_NAME = 'serviceworker-ex';
var CACHE_VERSION = 8;

// Extend this array to include all static files that you website loads.
var filesToCache = [
  '/yourservletcontext/js/ProgressiveApp.js',
];

self.oninstall = function(event) {
	
	console.warn("ServiceWorker: oninstall called");
	
  event.waitUntil(
    caches.open(CACHE_NAME + '-v' + CACHE_VERSION).then(function(cache) {
      return cache.addAll(filesToCache);
    })
  );
};

self.onactivate = function(event) {
	
  console.warn("ServiceWorker: onactive called");
  var currentCacheName = CACHE_NAME + '-v' + CACHE_VERSION;
  caches.keys().then(function(cacheNames) {
    return Promise.all(
      cacheNames.map(function(cacheName) {
        if (cacheName.indexOf(CACHE_NAME) == -1) {
          return;
        }

        if (cacheName != currentCacheName) {
          return caches.delete(cacheName);
        }
      })
    );
  });
};

self.onfetch = function(event) {

  var request = event.request;
  
  console.warn("ServiceWorker: onfetch called" + request.url);
  
  event.respondWith(
    caches.match(request).then(function(response) {
      if (response) {
        return response;
      }

      return fetch(request).then(function(response) {
        var responseToCache = response.clone();
        caches.open(CACHE_NAME + '-v' + CACHE_VERSION).then(
          function(cache) {
            cache.put(request, responseToCache).catch(function(err) {
              console.warn(request.url + ': ' + err.message);
            });
          });
        return response;
      });
    })
  );
};


// Communicate via MessageChannel.
self.addEventListener('message', function(event) {
  console.log(`Received message from main thread: ${event.data}`);
  event.ports[0].postMessage(`Got message! Sending direct message back - "${event.data}"`);
});

// Broadcast via postMessage.
function sendMessage(message) {
  self.clients.matchAll().then(function(clients) {
    clients.map(function(client) {
      return client.postMessage(message);
    })
  });
}
```
View Port meta tag
==================
With vaadin 8.2 you can add a view port meta tag using annotations:
The view port is required for any Responsive vaadin web app not just PWAs.

To be fully compliant you also need to add the @PushStateNavigation annotation available from Vaadin 8.2.
This changes view URLS form ../xxx/#viewname to ../xxx/viewname and makes the back button work!

Add the view port tag at the top of you existing UI class:
```
@Theme("mytheme")
@Viewport("width=device-width, initial-scale=1.0")
@PushStateNavigation
public class YourUI extends UI
{
```

Servlet
========
You need to enhance your existing Servlet to inject additional tags required for a PWA application.
If you have used one of the default Vaadin templates you should aready
have the servlet defined in the bottom of your UI class.
Extract the servlet to a seperate class file and update it as follows:

```
package your.package.name;

import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;

import org.apache.commons.io.IOUtils;
import org.jsoup.nodes.Element;

import com.vaadin.annotations.VaadinServletConfiguration;
import com.vaadin.server.BootstrapFragmentResponse;
import com.vaadin.server.BootstrapListener;
import com.vaadin.server.BootstrapPageResponse;
import com.vaadin.server.RequestHandler;
import com.vaadin.server.ServiceException;
import com.vaadin.server.SessionInitEvent;
import com.vaadin.server.SessionInitListener;
import com.vaadin.server.VaadinRequest;
import com.vaadin.server.VaadinResponse;
import com.vaadin.server.VaadinServlet;
import com.vaadin.server.VaadinSession;

@WebServlet(urlPatterns = "/*", name = "YourAppname", asyncSupported = true)
@VaadinServletConfiguration(ui = YourUI.class, productionMode = false)
public class YourServlet extends VaadinServlet
{
	private static final long serialVersionUID = 1L;

	@Override
	protected void servletInitialized() throws ServletException
	{
		super.servletInitialized();

		getService().addSessionInitListener(new SessionInitListener()
		{
			private static final long serialVersionUID = 1L;

			@Override
			public void sessionInit(SessionInitEvent event) throws ServiceException
			{
				event.getSession().addRequestHandler(new RequestHandler()
				{
					private static final long serialVersionUID = 1L;

					@Override
					public boolean handleRequest(VaadinSession session
                                            , VaadinRequest request
                                            , VaadinResponse response) throws IOException
					{
						String pathInfo = request.getPathInfo();
						InputStream in = null;

						// Handle requests for ServiceWorker.js as its in an
                                                // an abnormal location (/)
						if (pathInfo.endsWith("ServiceWorker.js"))
						{
                                                       // ensures that the scope is the whole web site.
							response.setHeader("Service-Worker-Allowed", "/");
							response.setContentType("application/javascript");
							in = getClass().getResourceAsStream("/ServiceWorker.js");
						}

						if (in != null)
						{
							OutputStream out = response.getOutputStream();
							IOUtils.copy(in, out);
							in.close();
							out.close();
							return true;
						}
						else
						{
							return false;
						}
					}
				});

				event.getSession().addBootstrapListener(new BootstrapListener()
				{
					private static final long serialVersionUID = 1L;

					@Override
					public void modifyBootstrapFragment(
							BootstrapFragmentResponse response)
					{
						// NOOP
					}

					@Override
					public void modifyBootstrapPage(BootstrapPageResponse response)
					{
						Element head = response.getDocument()
								.head();
 						/** Add tags to the head element to make this a PWA app **/
						
               					/** Give our app a title */
						head.prependElement("title").appendText("Your App Name");

						/** Icon for the home screen */
						head.prependElement("link")
						.attr("src", "/yourservletcontext/VAADIN/themes/mytheme/images/home-screen-192x192.png");
					
						/** Set the theme colour **/
						head.prependElement("meta")
								.attr("name", "theme-color")
								.attr("content", "#00b4f0");

						/** link to the manifest for the pwa **/
						head.prependElement("link")
								.attr("rel", "manifest")
								.attr("href", "VAADIN/manifest.json");

						/** Add the ProgressiveApp.js to the bottom of the page */
						Element body = response.getDocument().body();
						body.appendElement("script")
								.attr("type", "text/javascript")
								.attr("src", "./VAADIN/js/ProgressiveApp.js");
					}
				});
			}
		});
	}
}
```


ProgressiveApp.js
==============
`/src/main/webapp/VAADIN/js/ProgressiveApp.js
This script essentially loads the service worker.

```
if ('serviceWorker' in navigator) {
	navigator.serviceWorker.register('./ServiceWorker.js', { scope: '/' }).then((reg) => {
		if (reg.installing) {
			console.log('Service worker installing');
		} else if(reg.waiting) {
			console.log('Service worker installed');
		} else if(reg.active) {
			console.log('Service worker active');
		}
		else
			{
			console.log("Service worker I think the service work failed. reg: " + reg);
			}
		
	}).catch((error) => {
		console.log('Service worker Registration failed with ' + error); // Registration failed
	});

  // Communicate with the service worker using MessageChannel API.
  function sendMessage(message) {
    return new Promise((resolve, reject) => {
      const messageChannel = new MessageChannel();
      messageChannel.port1.onmessage = function(event) {
        resolve(`Direct message from SW: ${event.data}`);
      };

      navigator.serviceWorker.controller.postMessage(message, [messageChannel.port2])
    });
  }
}
```
Home Screen Icon
=================
`src/main/webapp/VAADIN/themes/mytheme/images/home-screen-192x192.png`

You need a icon (png file) to be displayed on the users home screen.
This MUST be 192x192.

Splash Screen Icon
==================
`src/main/webapp/VAADIN/themes/mytheme/images/splash-screen-512x512.png`

The splash screen is displayed when a user clicks the home screen icon whilst your web app loads.

Mobile friendly Styles
======================
The standard vaadin Valo themes are not setup for a mobile app.
To overcome this you are going to need to do a couple of things.

For each component that you need to be responsive to the size of the device you need to do something similar to:

```
	gardenBedName = new TextField("Label");
	topLine.addComponent(gardenBedName);
        // set the style name to one that we define in you custom style sheet later...
	gardenBedName.setStyleName("pwa-label");
        // Tell vaadin that this is a responsive component
	Responsive.makeResponsive(gardenBedName);

	Button btnSave = new Button("Save");
        // set the style name to one that we define in you custom style sheet later...
	btnSave.setStyleName("pwa-button");
        // Tell vaadin that this is a responsive component
	Responsive.makeResponsive(btnSave);
```
Now you need to define the responsive styles we used above.

In you custom theme.
`src/main/webapp/VAADIN/themes/mytheme/mytheme.scss`

```
@import "../valo/valo.scss";

@mixin mytheme {
  @include valo;

  // Insert your own theme rules here
  
  // the 'width-range' attribute says use this style when the device is 0-700 pixels wide.
  .pwa-heading[width-range="0-700"]
  {	
        font-weight: bold;
        font-size: 40px;
        line-height: 50px
  }
  .pwa-heading[width-range="701-4000"]
  {	
        font-weight: bold;
        font-size: 16px;
        line-height: 18px
  }
   .pwa-label[width-range="0-700"]
  {	
        font-weight: bold;
        font-size: 20px;
        line-height: 22px
  }

  .pwa-button[width-range="0-1080"]
  {	
  		// width: 200px;
       height: 50px;
  }
}
```

HTTPS 
=====
For your web app to act as a PWA it MUST be loaded using HTTPS.
During development, providing you access the site via 'localhost' this restriction is relaxed.

You can look at the Pi-gation install guide for details on getting your tomcat 8 instance running with HTTPS.
We use tomcat 8, Apache2 and Lets Encrypt (certbot) for the certificate (these are free).

Add your PWA to your mobile home screen
=======================================
Now the chrome team are a little vague in this area.
Apparently if the a user accesses your app a number of times chrome will eventually offer to add your PWA to the 
users home screen. The heuristics behind this are not documented and in at least one trial conducted chrome offer the user the option to add it to the home screen the first time they accessed the site.

You can however directly add the app to your home screen.
Open chrome on your mobile device.
Enter the URL to your web app (MUST be HTTPS!!!!!!).
Once the app loads click on the chrome menu '...'.
You should see an option
Add to Home Screen

Yeah! you are done!!!

`


