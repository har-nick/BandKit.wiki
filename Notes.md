## Public & Private Data

BandKit provides functions to fetch public and private data (with the correct token). One such case is when fetching a user's library data, where BandKit offers a function for both.

Be aware that, naturally, fetching public data will not offer you the same breadth of information as that of your private data, including:
* [Gateway URLs](https://github.com/har-nick/BandKit/blob/master/library/src/commonMain/kotlin/uk/co/harnick/bandkit/library/dto/item/owned/OwnedLibraryItemsResponse.kt#L21) to be used by [`fetchItemDownloadLinks`](https://github.com/har-nick/BandKit/blob/master/library/src/commonMain/kotlin/uk/co/harnick/bandkit/library/fetchItemDownloadLinks.kt#L25).
* Purchase information for library items.