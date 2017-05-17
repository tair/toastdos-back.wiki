The submission endpoint has a complex data format, since it can create multiple annotations and keywords with a single request.

Note that the submitter ID is derived from the user ID in the JWT.

```JS
{
	publicationId: 'doi or pubmed ID',			// Required
	genes: [						// List required
		{
			locusName: 'AT1G10000',			// Required
			geneSymbol: 'SYM',			// Optional
			fullName: 'Full name for locus'		// Optional
		}
	],
	annotations: [						// List required
		{
			type: 'MOLECULAR_FUNCTION',		// Required
			data: {
				locusName: 'AT1G10000',		// Required
				method: {
					id: 23			// `id` or `name` (but not both) required
				},
				keyword: {
					name: 'New keyword'	// `id` or `name` (but not both) required
				},
				evidence: 'URS00000EF184'	// Optional
			}
		},
	]
}
```
