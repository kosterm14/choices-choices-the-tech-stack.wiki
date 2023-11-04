## Tutorial
Ik heb de [Sanity documentatie](https://www.sanity.io/docs/create-a-schema-and-configure-sanity-studio) als tutorial gebruikt om zo een idee te krijgen van het inladen van data uit de CMS en deze te tonen op mijn website.

``` js
export default {
    name: 'pet',
    type: 'document',
    title: 'Pet',
    fields: [
      {
        name: 'name',
        type: 'string',
        title: 'Name'
      }
    ]
  }
```

Ik maak in bovenstaande code een pet voorwerp aan met een inputveld genaamd "Naam" dit is een string veld waarin je de naam van de pet invult. De code boven de velden (boven de fields array) geeft informatie mee over de pet. `name: 'pet'` geeft aan dat de JSON `"_type": "pet"` toegevoegd krijgt als je een nieuwe pet maakt. `type: 'document'` geeft aan dat het mogelijk moet zijn meerdere pets aan te maken.

```json
{
  "_createdAt": "2023-10-19T17:30:58Z",
  "_id": "66b57453-3dc7-4443-a8f1-ac9e2ab6c32a",
  "_rev": "H7kkerTOnXHQsGYdsZ1crw",
  "_type": "pet",
  "name": "Maya",
  "_updatedAt": "2023-10-20T09:04:49.397Z"
}
```

De bovenstaande JSON krijg je terug (in dit geval heb ik de naam Maya gemaakt).

```vue
<template>
  <div>
    <header>
      <h1>Sanity + Nuxt</h1>
    </header>
    <main>
      <h2>Pets</h2>
      <ul v-if="data?.length">
        <li v-for="pet in data" v-bind:key="pet._id">
          {{ pet.name }}
        </li>
      </ul>
      <p v-else>No pets to show</p>
      <h2>Data</h2>
      <div v-if="data">
        <pre v-if="data">{{ JSON.stringify(data, null, 2) }}</pre>
      </div>
      <div v-else>
        <div>¯\_(ツ)_/¯</div>
        <p>
          Your data will show up here when you've configured everything
          correctly
        </p>
      </div>
    </main>
  </div>
</template>

<script setup>
const query = groq`*[_type == "pet"]`;
const { data } = useSanityQuery(query);
</script>
```
De JSON display je op de index.vue. Hiervoor gebruik ik de bovenstaande tutorial code. Deze query toont alle pets.

## Resultaat
<img src= "https://github.com/kosterm14/choices-choices-the-tech-stack/assets/61830362/63bec6b5-3fb3-4863-b114-24604b696831" width= 50%>

Op deze manier kan ik alle data inladen die ik wil als ik deze in Sanity zet. Zo kan ik mijn website bouwen.