// Qontexa Drop - Service Worker: Teilen-Menü (Android), Benachrichtigungen
const CACHE = 'qd-share';
self.addEventListener('install', () => self.skipWaiting());
self.addEventListener('activate', e => e.waitUntil(self.clients.claim()));

self.addEventListener('fetch', e => {
  const u = new URL(e.request.url);
  if (e.request.method === 'POST' && u.pathname === '/share-target') {
    e.respondWith((async () => {
      const fd = await e.request.formData();
      const cache = await caches.open(CACHE);
      for (const k of await cache.keys()) await cache.delete(k);
      let i = 0;
      for (const f of fd.getAll('files')) {
        if (!f || !f.name) continue;
        await cache.put('/shared/' + (i++) + '/' + encodeURIComponent(f.name),
          new Response(f, { headers: { 'Content-Type': f.type || 'application/octet-stream' } }));
      }
      const text = [fd.get('title'), fd.get('text'), fd.get('url')].filter(Boolean).join('\n');
      if (text) await cache.put('/shared/text', new Response(text));
      return Response.redirect('/?shared=1', 303);
    })());
  }
});

self.addEventListener('notificationclick', e => {
  e.notification.close();
  e.waitUntil(self.clients.matchAll({ type: 'window', includeUncontrolled: true }).then(list => {
    for (const c of list) if ('focus' in c) return c.focus();
    return self.clients.openWindow('/');
  }));
});
