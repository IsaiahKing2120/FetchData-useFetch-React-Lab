Overview
FetchData: React component that renders data from an API.

useFetch(url): Custom hook that handles the async fetch with useState + useEffect, returning the fetched data for any URL you pass in.

What I built
A reusable data fetching hook (useFetch) that:

Accepts a URL.

Fetches JSON asynchronously.

Stores the result in component state.

A UI component (FetchData) that:

Calls useFetch to get data.

Uses .map() to render each item’s fields:

name

importance

benefits

best_time_to_intake
