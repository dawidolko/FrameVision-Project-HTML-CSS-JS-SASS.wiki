# FAQ

### Is FrameVision a real studio?

No. The studio, the team and the opening hours are invented. The tools are real and work in your browser.

### Does the planner send my booking?

No. The plan stays in your browser. You can print it, copy it or save it as a calendar file.

### Is the picture in the viewfinder a real camera?

No. It is one photograph per scene, blurred and brightened with the formulas of a real lens. See [[Viewfinder]].

### Why does the picture not blur on my computer?

The browser has no WebGL 2, or it is switched off. The photograph then stays as it is and only the brightness changes. The numbers under the picture are still right.

### How exact are the golden hour times?

Within a minute or two of published tables. The calculator does not know about hills, buildings or clouds.

### Can I add my own city?

Not on the page. In the code, add it with its coordinates and time zone to the list in [`js/lib/sun.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/lib/sun.js).

### I changed a page and the change is gone. Why?

The HTML files are written by the build. Edit the module in `src/pages/` and run `npm run build`.

### Does the site work without a connection?

Pages you have already opened do. The service worker keeps up to 60 files and uses them when the network does not answer.

### Which data does the site keep?

Your roll, finished assignments, plan, theme and accessibility settings, all in `localStorage` of your browser. Clearing the data of the site removes them.
