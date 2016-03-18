The map directive is inserted into a page by using an HTML tag named map.

`<map />`
This will render a Google Maps item onto the page.

In order to customize how the map looks, or what markers, if any, appear on the map, these attributes can be set on the map element:
* mapid - This is simply a string you assign. once the map is finished being rendered, it will be given an id that matches what you specify as a map id. This allows you to do css work on the map. `<map mapid="bigmap" />`
* markers - this takes in data bound from the parent's angular $scope. It should be an array of objects, that look like `{title:"some title",content:"<p>html content here</p><a href=\"link to something\">link</a>",lat:26.35,lon:-100}`
* options - This takes in data bound from the parent's angular $scope. It should be a JSON object containing the Google Maps map options. Their API can better cover what attributes it can have.