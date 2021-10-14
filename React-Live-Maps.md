Basic Anatomy of a Component

Coupling to AWS: In order to render anything on the map the application must have access to aws. The AWS keys are passed via context. This is not the best way to do it because we are now reliant on aws but in most cases we need to render images anyway. 

Mapbox has an imperative API, React has a Reactive / Event Driven / Subscription driven API. The method by which you translate one to another is using `useEffect`.

If I have an imperative function call `map.flyTo(lat: number, lon: number)`. You can use `useEffect` to call that function when lat/lon changes.

It would be a bad idea to pass around the instance of Map whenever we want to fly to a location. So instead I have state that is high enough in the component tree to be accessible by any component that needs it. I have a useEffect call that then subscribes to the lat/lon state which calls the `flyTo` function. I'm using this pattern for most of the map items. 

Sources:
A mapbox source is data that can be displayed on the map.

Layers:
A mapbox layer is a description of how to display the data inside a source no the map.

Scheme:
I made up the idea of a scheme. A scheme is a single source with an array of layers that style that source. The view within a tab is built of an array of Schemes. 

Images:
In order for an image to showup on the map it must be in the maps mini database of images. Then it must be referenced by 

Transformations: 
Before the data can be added as a source it needs to be in the geojson format which is simply json that is formatted specifically (don't over think geojson its just json). When I request data from graphql I run the data through a transformation function which transforms it into geojson so it can be used by Mapbox. 

I'm using a few different smaller libraries for manipulating geojson. They should really be consolidated into one library. I also wrote a few little helpers that do a similar thing. We should unify how we do this however we decide to do it. 