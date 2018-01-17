This page describes the basic requirements to create a Progressive Web App for vaadin.

Progressive web apps target mobile devices and allow you to launch you web app from a mobile devices home screen, it then looks like a native app !!

Requirements:
* manifest.json
* ServiceWorker.js
* ProgressiveApp.js
* View Port meta tag
* Servlet to inject headers and links/meta tags required for PWA.
* One 192x192 icon (png) for the home screen.
* Splash Screen icon at least 512x512
* SSL cert for your site.

Manifest.json
=============
This is the progressive web apps manifest and essentially the bit that tells chrome this is a PWA.

```

{
	"short_name": "Your App Short Name",
	"name": "Your apps full name",
	"display": "standalone",
	"start_url": "/yourhomepage",
	"theme_color": "#404549",
	"background_color": "#34373b",
	"orientation": "portrait",
	
	"icons": [
		{
			"src": "/irrigation/VAADIN/themes/mytheme/images/home-screen-192x192.png",
			"sizes": "192x192",
			"type": "image/png"
		},
		{
			"src": "/irrigation/VAADIN/themes/mytheme/images/splash-screen-512x512.png",
			"sizes": "512x512",
			"type": "image/png"
		}
	]
}
```

ServiceWorker
=============
The ServiceWorker.js is a 'background' service that runs in the browser. Google 'sw.js for chrome pwa'.
The ServiceWorker.js MUST reside in the root (/) folder of your webapp. For a maven project place it in

`/src/resources/ServiceWorker.js`

```
var CACHE_NAME = 'serviceworker-ex';
var CACHE_VERSION = 8;

// Extend this array to include all static files that you website loads.
var filesToCache = [
  '/irrigation/js/ProgressiveApp.js',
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
With vaadin 8 (.1?) you can add a view port meta tag using annotations:
The view port is required for any Responsive vaadin web app not just PWAs.

Add the view port tag at the top of you existing UI class:
```
@Theme("mytheme")
@Viewport("width=device-width, initial-scale=1.0")
public class YourUI extends UI
{
```

* Servlet to inject headers and links/meta tags required for PWA.



ProgressApp.js
==============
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
You need a icon (png file) to be displayed on the users home screen.
This MUST be 192x192.

Place the file in the below directory:
`src/main/webapp/VAADIN/themes/mytheme/images/home-screen-192x192.png`


Splash Screen Icon
==================
The splash screen is displayed when a user clicks the home screen icon whilst your web app loads.

Place the file in the below directory:
`src/main/webapp/VAADIN/themes/mytheme/images/splash-screen-512x512.png`





`


