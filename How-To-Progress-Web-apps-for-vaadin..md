This page describes the basic requirements to create a Progressive Web App for vaadin.

Progressive web apps target mobile devices and allow you to launch you web app from a mobile devices home screen, it then looks like a native app !!

Requirements:
* ServiceWorker.js
* ProgressiveApp.js
* One 192x192 icon (png) for the home screen.
* Code in you base servlet to inject headers and links/meta tags required for PWA.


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