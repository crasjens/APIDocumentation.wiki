## Welcome to the API Documentation wiki! - det siger de i udlandet.

Jeg bruger swaggerhubs platform, som udgangspunkt til at vise, hvordan man kan dokumentere et api med GF Markdown i en github wiki. 

Den her Wiki har jeg klonet lokalt, så jeg har en kæde kørende, når jeg skal lave ændringer. Og det er unægteligt noget nemmere at lave ændringer i vscode i stedet for at fedte med browseren.

En kort forklaring på, hvad der væsentligt, når man skal dokumentere et api er følgende:
- hvordan finder jeg api'et
- hvordan autoriserer jeg adgangen til det
- hvilken funktionalitet har det.
- hvad skal jeg sende af request og paramtere
- hvad får jeg retur. 

Navent på api'et er Petstore. Det er til dig, der skal administrere en webside for en dyrehandel. Du kan tilføje dyr, søge på dyr efter tags, søge på dyr efter id. TIlføje dyr, og selvfølglig slette dyr, når der ikke længere er brug for dem - eller de er døde. Det er tanken bag api'et; dets funktionalitet.

J har tænkt at bruge sidebar i github wikke som disposition, og jeg vil dels forsøge at dokumentere api'et - petstore - og dels selve arbejdsgangen med at få det gjort på de tre platforme: Swagger, Postman og GitHub Wike. Bare for at få lidt rutine.

her er min intro: 

## Presentation of the API I made on swagger

This is a demonstration API named Petstore, used to showcase how this platform and OpenAPI work and supplement each other.  

All endpoints are open for testing, and you can use the API-key `special-key`. Just click the "Authorize" button below to see the security schemes used by the API. The format is **api_key** (type: `apiKey`, in: `header`, name: `api_key`), and you simply enter `special-key` as the value.  
    
This page is just a fraction of what SwaggerHub is capable of. Learn more about [Swagger](https://swagger.io).

And already at this early stage it has become clear that this is not how et should be written in here - but i will leave it for now.
