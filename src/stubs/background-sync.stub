const SYNC_STORE_NAME = 'offline-requests';
const DB_NAME = 'laravel-pwa-sync';
const DB_VERSION = 1;

function openDB() {
    return new Promise((resolve, reject) => {
        const request = indexedDB.open(DB_NAME, DB_VERSION);
        request.onupgradeneeded = (event) => {
            const db = event.target.result;
            if (!db.objectStoreNames.contains(SYNC_STORE_NAME)) {
                db.createObjectStore(SYNC_STORE_NAME, { keyPath: 'id', autoIncrement: true });
            }
        };
        request.onsuccess = () => resolve(request.result);
        request.onerror = () => reject(request.error);
    });
}

async function queueRequest(request) {
    let body;
    let headers = Object.fromEntries(request.headers.entries());

    if (request.headers.get('content-type') && request.headers.get('content-type').includes('multipart/form-data')) {
        // FormData needs special handling if we want to serialize it
        const formData = await request.clone().formData();
        body = JSON.stringify(Object.fromEntries(formData.entries()));
        headers['content-type'] = 'application/json'; // Convert to JSON for easier sync
    } else {
        body = await request.clone().text();
    }

    const db = await openDB();
    const tx = db.transaction(SYNC_STORE_NAME, 'readwrite');
    const store = tx.objectStore(SYNC_STORE_NAME);

    const serializedRequest = {
        url: request.url,
        method: request.method,
        headers: headers,
        body: body,
        timestamp: Date.now()
    };

    store.add(serializedRequest);

    if ('serviceWorker' in navigator && 'SyncManager' in window) {
        try {
            const registration = await navigator.serviceWorker.ready;
            await registration.sync.register('laravel-pwa-sync');
        } catch (e) {
            console.error('[Laravel PWA] Background Sync registration failed:', e);
        }
    }
}

// navigator.onLine lags behind: for a second or two after the network drops
// it still says true, and a plain form POST then ends on the browser's own
// "no internet" page. So before letting a form go, check the server is
// really reachable with a tiny request.
async function isReachable() {
    if (!navigator.onLine) {
        return false;
    }

    const controller = new AbortController();
    const timer = setTimeout(() => controller.abort(), 3000);

    try {
        // HEAD skips the service worker cache (it only handles GET), so this
        // always asks the network.
        await fetch('/manifest.json', { method: 'HEAD', cache: 'no-store', signal: controller.signal });
        return true;
    } catch (e) {
        return false;
    } finally {
        clearTimeout(timer);
    }
}

async function queueForm(form, submitter) {
    const request = new Request(form.action, {
        method: 'POST',
        body: new FormData(form, submitter),
        headers: {
            'Accept': 'application/json'
        }
    });

    await queueRequest(request);
    alert('You are offline. Your form submission has been queued and will be synced when you are back online.');
}

// Intercept form submissions
document.addEventListener('submit', async (event) => {
    const form = event.target;

    // Already handled elsewhere (Livewire's wire:submit and similar), or not a POST.
    if (event.defaultPrevented || form.method.toLowerCase() !== 'post') {
        return;
    }

    // Second pass after the check below: let the browser submit it normally.
    if (form.dataset.pwaSyncChecked) {
        delete form.dataset.pwaSyncChecked;
        return;
    }

    event.preventDefault();
    const submitter = event.submitter || null;

    if (await isReachable()) {
        form.dataset.pwaSyncChecked = '1';
        form.requestSubmit(submitter);
        return;
    }

    await queueForm(form, submitter);
});

// The browser drops a sync after its last retry. If anything is still queued
// when the page opens or the connection comes back, register the sync again
// so the service worker picks it up.
async function resumePendingSync() {
    if (!('serviceWorker' in navigator) || !('SyncManager' in window)) {
        return;
    }

    try {
        const db = await openDB();
        const count = await new Promise((resolve, reject) => {
            const request = db.transaction(SYNC_STORE_NAME, 'readonly').objectStore(SYNC_STORE_NAME).count();
            request.onsuccess = () => resolve(request.result);
            request.onerror = () => reject(request.error);
        });
        db.close();

        if (count > 0) {
            const registration = await navigator.serviceWorker.ready;
            await registration.sync.register('laravel-pwa-sync');
        }
    } catch (e) {
        console.error('[Laravel PWA] Could not resume Background Sync:', e);
    }
}

window.addEventListener('online', resumePendingSync);
window.addEventListener('load', resumePendingSync);

// Optional: Intercept fetch requests (might be too intrusive if not careful)
// This is just a helper that developers can use
window.laravelPwaSync = {
    queue: queueRequest
};
