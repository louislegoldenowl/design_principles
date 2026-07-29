# AXIOS

## Axios vs Native Fetch
|Native fetch|Axios|
|---|---|
|- Built in |- Library|
|- Light weight |- Large scale |
|- Manually handle |- Auto JSON parsing and serialization|
|- Manually handle status |- Reject any != 200 status |
|- Control the code |- Add progress bar |

**Native fetch**
```
            // 1. use native fetch API
            try {
                const res = await fetch(`https://livekit.callmelouis.com/api/v1/scores/${encodeURIComponent(trimmedQuery)}`, {
                    method: 'GET',
                    headers: {
                    'Content-Type': 'application/json',
                    },
                    next: { revalidate: 60 }
                });

                if (res.ok) {
                    const results = await res.json();
                    if (results && !results.success) {
                        setErrorMsg(`No student record found for Candidate ID: "${trimmedQuery}"`);
                    }
                    setResult(results);
                } else {
                    setErrorMsg(`Record not found or database returned status ${res.status}.`);
                }
            } catch (error) {
                console.error('Error fetching search results:', error);
                setErrorMsg("Could not establish connection to the score database.");
            }
```

**Axios**
```
            // 2. Use axios
            try {
                    const response = await axios.get(`https://livekit.callmelouis.com/api/v1/scores/${encodeURIComponent(trimmedQuery)}`);
                    // console.log(response.data);   // The parsed JSON body
                    // console.log(response.status); // e.g., 200
                    setResult(response.data);
                    if (response.data && !response.data.success) {
                        setErrorMsg(`No student record found for Candidate ID: "${trimmedQuery}"`);
                    }
                } catch (error) {
                    setErrorMsg(`Could not establish connection to the score database with error ${error}`);
                }
            }
```