# Mongoose

## Wat is Mongoose?

Mongoose is een Object Document Mapper (ODM). Met mongoose kan je een object benoemen met een schema die dan gemapt wordt in een MongoDB document. Met schema's kan je gemakkelijk zeggen hoe je data eruit komt te zien. Mongoose maakt het makkelijker om met MongoDB te werken dankzij het maken van schema's. Een schema kan 10 verschillende SchemaTypes hebben:

1. String
2. Number 
3. Date
4. Buffer
5. Boolean
6. Mixed 
7. ObjectId
8. Array
9. Decimal128
10. Map 

Schema's zijn 'strongly-typed' en je moet dus voor elk variabel het juiste SchemaType geven want anders werkt het niet. Wanneer je een schema hebt kan je die in een model verwerken. Dankzij een model kan je interacteren met MongoDB. Het handige aan Mongoose is dat dankzij een schema en model het makkelijker is om te werken met data omdat het een object wordt en niet losse data. Hierdoor wordt het minder abstract. 

## Hoe gebruik je mongoose?

Om mongoose te kunnen gebruiken moet je eerst Mongoose installeren via de terminal.

`$ npm install mongoose --save`

Dan moet je in de server een connectie met de database maken.

`const mongoose = require('mongoose');`
 
`mongoose.connect('uri');`

Wanneer mongoose en de database een connectie hebben kan je een schema maken. Met de schema zeg je hoe de data eruit komt te zien en welke SchemaTypes het zijn. 

`const UserSchema = new Schema({ firstName: String, lastName: String });`

Een schema is een soort gietvorm waarmee je data kan vormgeven en een model is dat de uiteindelijke vorm. 

`const userModel = mongoose.model('User', UserSchema);`

Om data op te slaan moet je een nieuwe variabel maken en die opslaan.

`const userDocument = new userModel({ firstName: 'Max', lastName: 'Wieringa' });`

`userDocument.save();`

## Bronnen

Mongoose documentation. (2018, 17 januari). Geraadpleegd op 13 april 2020, van [https://mongoosejs.com](https://mongoosejs.com)

Munro, J. (2017, 9 oktober). An Introduction to Mongoose for MongoDB and Node.js. Geraadpleegd op 13 april 2020, van [https://code.tutsplus.com/articles/an-introduction-to-mongoose-for-mongodb-and-nodejs--cms-29527](https://code.tutsplus.com/articles/an-introduction-to-mongoose-for-mongodb-and-nodejs--cms-29527)