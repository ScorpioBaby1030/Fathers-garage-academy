# Architecture

The current release is a self-contained HTML application. Its existing styling and interaction logic are bundled in `index.html` to keep first deployment simple for a beginner using Android. The PWA shell adds a manifest, install icons, and a service worker. A future refactor can separate CSS, JavaScript, course data, and simulation modules after the first deployment is verified.
