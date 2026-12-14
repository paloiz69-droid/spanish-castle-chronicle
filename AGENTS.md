# Architecture rules

- Keep castle-specific visit badge details and contact link labels/targets in catalogue data, with shared renderers falling back to global defaults; this isolates factual corrections from other castles and search options.

- Keep planner navigation UI in the existing route; use the browser-safe planner-navigation helper for current-location GPS URLs, separate from the unchanged fixed-origin planned-leg and complete-itinerary builders and localStorage persistence, so navigation cannot overwrite the planned route.
- Measure the live sticky header for planner scrolling and docking offsets rather than assuming a fixed mobile height, because mobile search and navigation change its height.
- Use the shared YoutubeVideo component for documentary thumbnails, deriving validated individual IDs from catalogue URLs and opening standard external links without iframes; this avoids player overhead and embedding restrictions.
- Planner "Abrir parada" buttons use the place-search builder in planner-navigation for every stop; the return leg and "Calcular mi ruta" keep fixed-origin directions. The isolated trial page keeps its own constant, unlisted with noindex.
- Planner in-progress selection (stops, origin, return) persists under its own localStorage key (planner-progress); there is no next-stop or progress tracking because the user rejected controls that require returning from Google Maps to Kdronazo. Saved routes are never touched.