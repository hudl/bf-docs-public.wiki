# Client API

All API Endpoints that start with `http://<cms domain>/api/client/`

+ [Authentication](#markdown-header-authentication)
+ [RESTful Requirements](#restful-requirements)
+ [Supported Read-only Requests](#markdown-header-supported-read-only-requests)
    + [Account Info](#markdown-header-account-info)
    + [Timezone Info](#markdown-header-timezone-info)
    + [Listing Broadcasts](#markdown-header-listing-broadcasts)
    + [Listing Sites](#markdown-header-listing-sites)
    + [Listing Sections](#markdown-header-listing-sections)
    + [Listing Playlists](#markdown-header-listing-playlists)
    + [Listing Video Sources](#markdown-header-listing-video-sources)
    + [Listing Video Source Schedules](#markdown-header-listing-video-source-schedules)
    + [Listing User Data](#markdown-header-listing-user-data)
+ [Supported Write Requests](#markdown-header-supported-write-requests)
    + [Broadcasts](#markdown-header-broadcasts)
    + [Sections](#markdown-header-sections)
    + [Playlists](#markdown-header-playlists)
    + [Video Source Schedules](#markdown-header-video-source-schedules)
+ [New Auth](#markdown-header-authentication-api)

***
## Authentication

All requests made to the Volar CMS are required to be authenticated using an api key and a signature.  the api key will never change, and is unique to every user in the Volar CMS's database.  The signature, however, may change with every request you make to the system.

+ [API User Creation](#markdown-header-api-user-creation)
+ [Signature Generation](#markdown-header-signature-generation)

### API User creation
In order to connect to the Volar api, you first have to have an API User.
Do the following:
 1. Log in to the volar administration panel.
 2. Click 'Users' in the navigation bar.
 3. Click 'Operations' (right of the title of the page), click "Manage API Users".
 4. The page that loads displays all the API users that have been created, along with their permissions.  To create one, select "Create API User" under this page's Operations menu.
 5. fill in the description for this api user and click 'save'.

Once the user has been created, you will see two new pieces of information for it - the api key and secret key.  You need to know this information in order to successfully make requests to the volar service.  Don't worry about writing it down - this information is stored and is always accessible to you in this panel.

### Signature Generation
Now that you have the api key and secret key, you're almost ready to make requests to the volar api.  However, first you have to generate a signature.  Your code should first know the following:
+ the endpoint you are making requests to.  This will vary depending on the type of information you're dealing with.  for example, if you want to get the list of sites available to your API user, your endpoint is `api/client/info`
+ the type of request being made.  this will either be `GET` or `POST`, and varies with the type of information you're dealing with.
+ the GET parameters you're sending to the CMS.  _This includes the `api_key` parameter_
+ the request's POST body

Now that you have this information, you can generate the signature by doing the following:
 1. start with the API user's secret key.  in this example, my user's secret key is 'JVJys$vZ-d8im2E:zLRO5UzWXd.A#V$i'
 2. append the type of request you're making.  in this example, it's 'GET'
 3. now append the endpoint, being sure the trim the `/` from either end before doing so.  in this example, I want to get the list of broadcasts, which is `api/client/broadcast`
 4. sort the GET parameters by parameter name;  if your GET parameters are thus:
   * site=default
   * sort_dir=DESC
   * sort_by=date
   * api_key=934bf28ae6c5575b3bb6e3e94da47cde

    They should now be sorted as thus:
   * api_key=934bf28ae6c5575b3bb6e3e94da47cde
   * site=default
   * sort_by=date
   * sort_dir=DESC
 5. append each GET parameter.  _Do not separate with '&'_
 6. append the post body.  since this example is GET, there is no post body.

So far, we should have the following string:
`JVJys$vZ-d8im2E:zLRO5UzWXd.A#V$iGETapi/client/broadcastapi_key=934bf28ae6c5575b3bb6e3e94da47cdesite=defaultsort_by=datesort_dir=DESC`

Now comes the tricky part:
 7. hash the string, using the sha256 algorithm
 8. base64 encode the result, and trim to 43 characters.
 9. trim any '=' characters from the end of the string.
 10. urlencode the string.

in this example, our signature is `gpa4quYIXcOse2lU2RyhzRZ1IAVN2o6IG8pJPOmEOfU`

include this signature with the request:
```text
http://<cms domain>/api/client/broadcast?api_key=934bf28ae6c5575b3bb6e3e94da47cde&
signature=gpa4quYIXcOse2lU2RyhzRZ1IAVN2o6IG8pJPOmEOfU&site=default&sort_by=date&sort_dir=DESC
```

***
## RESTful Requirements

We'll be following the following guidelines with how Requests from clients will be sent (taken from [http://www.restapitutorial.com/lessons/restquicktips.html](http://www.restapitutorial.com/lessons/restquicktips.html)):

> GET
>  Read a specific resource (by an identifier) or a collection of resources.
>  PUT
>  Update a specific resource (by an identifier) or a collection of resources. Can also be used to create a specific resource if the resource identifier is known before-hand.
>  DELETE
>  Remove/delete a specific resource by an identifier.
>  POST
>  Create a new resource. Also a catch-all verb for operations that don't fit into the other categories.

***
## Supported read-only requests
_note - all requests require the api key and signature to be supplied.  other required fields will be indicated per api-call_

+ [Account Info](#markdown-header-account-info)
+ [Timezone Info](#markdown-header-timezone-info)
+ [Listing Broadcasts](#markdown-header-listing-broadcasts)
+ [Listing Sites](#markdown-header-listing-sites)
+ [Listing Sections](#markdown-header-listing-sections)
+ [Listing Playlists](#markdown-header-listing-playlists)
+ [Listing Video Sources](#markdown-header-listing-video-sources)
+ [Listing Video Source Schedules](#markdown-header-listing-video-source-schedules)

### Account Info
Sometimes, you may need to query the api to check what sites you have access to.  to do this, hit the following endpoint:
`http://<cms domain>/api/client/info`

##### Accepted parameters:
* __optional__
    * `page` - current page of listings.  pages begin at '1'
    * `per_page` - number of sites to display per page.  maximum of 50, defaults to 25
    * `sort_by` - data field to use to sort.  allowed fields are status, id, title.  defaults to title.
    * `sort_dir` - direction of sort.  allowed values are 'asc' (ascending) and 'desc' (descending)
    * `id` - id of site - useful if you only want to get details of a single site
    * `slug` - slug of site.  useful for searches, as this accepts incomplete titles and returns all matches.
    * `title` - title of site.  useful for searches, as this accepts incomplete titles and returns all matches.

##### Returned object
* `item_count` - Number of elements total (based on query parameters)
* `per_page` - Number of elements on this page.  Will typically match what was passed, unless an invalid value was passed.
* `page` - Current page of results
* `num_pages` - Total number of pages
* `sort_by` - Field that list is sorted by
* `sort_dir` - Direction that list is sorted.  Will always be "ASC" or "DESC".
* `id` - Matches what was originally passed.  Blank if not passed.
* `slug` - Matches what was originally passed.  Blank if not passed.
* `title` - Matches what was originally passed.  Blank if not passed.
* `sites` - list of objects in the following format:
    * `id` - id of site
    * `slug` - site slug.  used in broadcast, playlist, and section queries below.
    * `title` - title of site.
    * `customer` - object in the following format:
        * `id` - id of customer
        * `title` - title of customer

### Timezone Info
Some requests (such as the creation & modification of broadcasts) accept a timezone parameter.  However, the timezone must be in a specific format.  using this call, you can get a list of supported timezones. The endpoint is:

`http://<cms domain>/api/client/info/timezones`
##### Accepted parameters
* __required__
    * `site` - slug of site user is attached to.  doesn't really matter what the value is, but it is required.
* __optional__
    * `filter` - Use this if you want to filter the list to a specific set.  If `country` is not supplied, UTC will always be in the set.
    * `country` - 2-character ISO 3166-1 compatible country code to filter list to.

##### Returned object
* `timezones` - list of timezone strings.

### Listing Broadcasts
To get a list of broadcasts, use the following endpoint:
`http://<cms domain>/api/client/broadcast`

##### Accepted parameters (via GET)
*   __required__ (one of the following is required)
    *   `site` - _String_ slug of site to filter to.
    *   `sites` - _Array_ list of slugs (_String_) to filter to
    *   `site_id` - _Int_ or _Array_ of _Int_ id(s) of the site to filter to
*   __optional__
    *   `list` - _String_ type of list.  allowed values are 'all', 'archived', 'scheduled' or 'upcoming', 'upcoming_or_streaming', 'streaming' or 'live'. Defaults to 'all'
    *   `page` - _Int_ current page of listings.  pages begin at '1'
    *   `per_page` - _Int_ number of broadcasts to display per page.  max is 50, defaults to 25
    *   `autoplay` - _Boolean_ true or false.  defaults to false.  used in embed code to prevent player from immediately playing.
    *   `section_id` - _Int_ id of [section](#markdown-header-section-list) you wish to limit list to
    *   `exclude_section_id` - _Array_ of _Int_ or _Int_ section ids to exclude from the results. Defaults to null.
    *   `playlist_id` - _Int_ id of [playlist](#markdown-header-playlist-list) you wish to limit list to
    *   `id` - _Int_ id of broadcast - useful if you only want to get details of a single broadcast
    *   `title` - _String_ title of broadcast.  useful for searches, as this accepts incomplete titles and returns all matches.
    *   `volume` - _Boolean_ Flag to indicate whether the volume controls on the embed player should be included as part of the embed code.  False if not passed.
    *   `embed_width` - _Int_ width (in pixels) that embed should be.  defaults to 640
    *   `before` - _String_ return broadcasts that occur before specified date.  can be a date string or integer timestamp.  note that date strings should be in standard formats so that they can be property converted to make database comparisons.  Also note that it is assumed to be in the UTC timezone.
    *   `after` - _String_ return broadcasts that occur after specified date.  can be a date string or integer timestamp.  note that date strings should be in standard formats.  Also note that it is assumed to be in the UTC timezone.
        * _note - if both before and after are included, broadcasts between the supplied dates are returned._
    *   `date_modified_after` - _String_ return broadcasts that have been modified after the specified date. Same format as after.  null if not passed.
    *   `date_modified_before` - _String_ return broadcasts that have been modified before the specified date. Same format as before.  null if not passed.
        * _note - if both before and after are included, broadcasts between the supplied dates are returned._
    *   `sort_by` - _String_ data field to use to sort.  allowed fields are 'date' (of broadcast), 'status', 'id', 'title', 'description'. Defaults to 'date'.
    *   `sort_dir` - _String_ direction of sort.  allowed values are 'asc' (ascending) and 'desc' (descending). Defaults to 'desc'.
    *   `shared` - _Boolean_ flag for finding broadcasts that are not part of the site(s) specified but are shared to them. Defaults to true.
    *   `include_durations` - _Boolean_ Flag to include live and current broadcast durations. Defaults to false.
    *   `include_deletions` - _Boolean_ Flag to include deleted results in the results. Defaults to false.
    *   `deleted_page` - _Int_ requesting the page number of deleted broadcast results. Defaults to null.
    *   `viewer_status` - _Int_ a bitflag that filters broadcasts returned. If `list` is omitted or set to 'all', then this filter will be active. Bitflag flag values:
        - 1 - Upcoming
        - 2 - Live (Broadcasts that are streaming or stopped)
        - 4 - On-Demand (Broadcasts that are archived)
        Combine bitflag values for multiple filters (e.g. _3_ includes both Upcoming and Live broadcasts)
    *   `default_video_source` - _Int_ requesting the video source(s) you would like to see broadcasts for. Defaults to null.


##### Returned object
*   `list` - _String_ Type of list.  Allowed values are 'all', 'archived', 'scheduled' or 'upcoming', 'upcoming_or_streaming', 'streaming' or 'live'.  Depends on original request.
*   `item_count` - _Int_ Number of elements total (based on query parameters)
*   `per_page` - _Int_ Number of elements on this page.  Will typically match what was passed, unless an invalid value was passed.
*   `page` - _Int_ Current page of results. 0 if no results.
*   `num_pages` - _Int_ Total number of pages. 0 if no results
*   `user_id` - _Int_ The user_id that was logged into the CMS to process this request. Typically is 0, indicating guest user/no login.
*   `autoplay` - _Boolean_ Matches what was originally passed.  False if not passed.
*   `volume` - _Boolean_ Matches what was originally passed.  False if not passed.
*   `embed_width` - _Int_ Matches what was originally passed.  640 if not passed.
*   `sort_by` - _String_ Field that list is sorted by
*   `sort_dir` - _String_ Direction that list is sorted.  Will always be "ASC" or "DESC".
*   `id` - Matches what was originally passed.  null if not passed.
*   `site` - _String_ Matches what was originally passed.  Doesn't appear in return if nothing was passed.
*   `site_id` - _Array_ of _Int_ Matches what was originally passed.  Doesn't appear in return if nothing was passed.
*   `sites` - _Array_ Matches what was originally passed.  Doesn't appear in return if nothing was passed.
*   `stream_name` - _Array_ of _String_ or _String_ Matches what was originally passed.  null if not passed.
*   `title` - _String_ Matches what was originally passed.  null if not passed.
*   `section_id` - _Int_ Matches what was originally passed.  null if not passed.
*   `exclude_section_id` - _Array_ of _Int_ or _Int_ section ids to exclude from the results. null if not passed.
*   `playlist_id` - _Int_ Matches what was originally passed.  null if not passed.
*   `after` - _String_ Matches what was originally passed.  null if not passed.
*   `before` - _String_ Matches what was originally passed.  null if not passed.
*   `date_modified_after` - _String_ Matches what was originally passed.  null if not passed.
*   `date_modified_before` - _String_ Matches what was originally passed.  null if not passed.
*   `shared` - _Boolean_ Matches what was originally passed. true if not passed.
*   `include_deletions` - _Boolean_ Matches what was originally passed. true if not passed.
*   `viewer_status` - _Int_ a bitflag that filters broadcasts returned.
*   `broadcasts` - _Array_ list of broadcast objects (_Dict_) with the following format:
    *   `id` - _Int_ id of broadcast
    *   `site` - _String_ site slug of the site that owns the broadcast
    *   `site_id` - _Int_ site id of the site that owns the broadcast
    *   `site_title` - _String_ site title of the site that owns the broadcast
    *   `section_id` - _Int_ section id broadcast is assigned to
    *   `section_title` - _String_ title of the section that the broadcast is assigned to
    *   `title` - _String_ title of broadcast
    *   `description` - _String_ HTML formatted description of broadcast
    *   `template_id` - _Int_ Template ID that the broadcast uses
    *   `template_data` - _Dict_ Template data that the broadcast uses. Will be empty Dict if template_id is null
    *   `date` - _String_ date that broadcast is scheduled.  note that it is set to the UTC timezone.
    *   `timezone` - _String_ timezone that is assigned to the broadcast
    *   `expected_duration` - _Int_ expected duration of broadcast in seconds
    *   `status` - _String_ status of broadcast.
    *   `hidden` - _Boolean_ if the broadcast should be hidden from the user **(is this really used?)**
    *   `embed_code` - _String_ HTML code to use to embed the broadcast into a webpage (uses an iframe HTML element)
    *   `region_blocking` - _Boolean_ if broadcast has geoblocking rules
    *   `domain_blocking` - _Boolean_ if broadcast has domain blocking rules (whitelist and/or blacklist)
    *   `large_image` - _String_ url to poster image uploaded to broadcast (large version)
    *   `medium_image` - _String_ url to poster image uploaded to broadcast (medium version)
    *   `small_image` - _String_ url to poster image uploaded to broadcast (small version)
    *   `date_modified` - _String_ date that the broadcast was last modified
    *   `shared_sites` - _Array_ list of site slugs (_String_) of sites that this broadcast is shared with
    *   `download_url` - _String_ url to start the download process (blank if video is not available for download)
    *   `require_login` - _String_ whether the broadcast requires login (or is PPV). Expected values: "no", "login", "ppv"
    *   `default_video_source` - _Int_ video source the broadcast is associated with. 
    *   `shared` - _Boolean_ whether the broadcast is shared to one or more other sites
    *   `duration` - _Float_ the current duration of the broadcast
    *   `live_duration` - _Float_ the duration of the broadcast when it was live
*   `num_deleted` - _Int_ total number of broadcasts deleted given in the results. Doesn't appear in return results if include_deletions is false.
*   `deleted_page` - _Int_ current page number of deleted broadcast results. Doesn't appear in return results if include_deletions is false.
*   `deleted_num_pages` - Int_ number of pages of deleted broadcast results. Doesn't appear in return results if include_deletions is false.
*   `deleted` - _Array_ list of deleted broadcast objects (_Dict_) with the following format: (Doesn't appear in return results if include_deletions is false.)
    *   `id` - _Int_ the broadcast id
    *   `site_id` - _Int_ the site id that owns the broadcast
    *   `site` - _String_ the site slug that owns the broadcast
    *   `date_deleted` - _String_ the date and time that the broadcast was deleted. (*Likely UTC, may be server time.*)

### Listing Sites
To get a list of sites, use the following endpoint:
`http://<cms domain>/api/client/site`

##### Accepted parameters
* __required__ (one of the following)
    * `site` - _String_ or _Array_ of _String_ slug(s) of the site to filter to.
    * `id` - _Int_ id of site - useful if you only want to get details of a single site.
    * `title` - _String_ title of site.  useful for searches, as this accepts incomplete titles and returns all matches.
    * `customer_id` - _Int_ id of site.
    * `site_ids` - _Array_ list of site ids (_Int_) to filter to.
    * `slug` - slug of site.  does *not* accept incomplete titles.
* __optional__
    * `page` - _Int_ current page of listings.  pages begin at '1'.
    * `per_page` - _Int_ number of sites to display per page.  max is 100, defaults to 25.
    * `date_modified_after` - _String_ return sites that have been modified after the specified date. null if not passed.
    * `date_modified_before` - _String_ return sites that have been modified before the specified date. null if not passed.
    * `sort_by` - _String_ data field to use to sort.  allowed fields are 'id', 'title', 'description', `date_modified`. Defaults to 'title'.
    * `sort_dir` - _String_ direction of sort.  allowed values are 'asc' (ascending) and 'desc' (descending). Defaults to 'asc'.
* __required for location search__ 
    * `center` - _String_ lat long pair of the point you are searching from. `Ex: lat,lon` no spaces required.
    * `north_west` - _String_ lat long pair of the north westernmost point of your search area.
    * `south_east` - _String_ lat long pair of the south easternmost point of your search area.

##### Returned object
* `page` - _Int_ current page of results. 1 if no results.
* `num_pages` - _Int_ total number of pages. 0 if no results.
* `per_page` - _Int_ number of elements on this page.  will typically match what was passed, unless an invalid value was passed.
* `num_items` - _Int_ number of elements total (based on query parameters).
* `sort_by` - _String_ field that list is sorted by.
* `sort_dir` - _String_ direction that list is sorted.  will always be "ASC" or "DESC".
* `id` - _Int_ matches what was originally passed.  null if not passed.
* `title` - _String_ matches what was originally passed.  null if not passed.
* `customer_id` - _String_ matches what was originally passed.  null if not passed.
* `date_modified_after` - _String_ matches what was originally passed.  null if not passed.
* `date_modified_before` - _String_ matches what was originally passed.  null if not passed.
* `sites` - _Array_ list of site objects (_Dict_) with the following format:
    * `id` - _Int_ id of site.
    * `title` - title of section.
    * `slug` - _String_ site slug.
    * `customer_id` - _Int_ id of customer.
    * `date_modified` - _String_ date that the site was last modified.
    * `large_image` - _String_ url to image for site (large version)
    * `medium_image` - _String_ url to image for site (medium version)
    * `small_image` - _String_ url to image for site (small version)
* `If location search params have been passed to the endpoint the following data will be returned:`
    * `lat` - _String_ latitude value of the sites location
    * `lon` - _String_ longitude value of the sites location
    * `distance` - _Int_ straight line distance from the center point to the site location.
* `success` - _Boolean_ to indicate success or failure of the request.

### Listing Sections
To get a list of sections, use the following endpoint:
`http://<cms domain>/api/client/section`

##### Accepted parameters
 * __required__ (one of the following)
   * `site` - slug of site to filter to.
   * `section_ids` - _Array_ list of section ids (_Int_) to filter to.
 * __optional__
   * `page` - current page of listings.  pages begin at '1'
   * `per_page` - number of broadcasts to display per page.  max 50, defaults to 25.
   * `broadcast_id` - id of broadcast you wish to limit list to.  will always return 1 section in this case
   * `video_id` - id of video you wish to limit list to.  will always return 1 section in this case.  _note this is not fully supported yet_.
   * `id` - id of section - useful if you only want to get details of a single section
   * `title` - title of section.  useful for searches, as this accepts incomplete titles and returns all matches.
   * `sort_by` - data field to use to sort.  allowed fields are id, title.  defaults to title.
   * `sort_dir` - direction of sort.  allowed values are 'asc' (ascending) and 'desc' (descending).  default is asc.

##### Returned object
 * `item_count` - Number of elements total (based on query parameters)
 * `per_page` - Number of elements on this page.  Will typically match what was passed, unless an invalid value was passed.
 * `page` - Current page of results
 * `num_pages` - Total number of pages
 * `sort_by` - Field that list is sorted by
 * `sort_dir` - Direction that list is sorted.  Will always be "ASC" or "DESC".
 * `id` - Matches what was originally passed.  Blank if not passed.
 * `title` - Matches what was originally passed.  Blank if not passed.
 * `broadcast_id` - Matches what was originally passed.  Blank if not passed.
 * `video_id` - Matches what was originally passed.  Blank if not passed.
 * `site` - Matches what was originally passed.  Blank if not passed.
 * `sections` - list of section objects, in the following format:
   * `id` - id of section
   * `title` - title of section
   * `description` - description of section


### Listing Playlists
To get a list of playlists, use the following endpoint:
`http://<cms domain>/api/client/playlist`

##### Accepted parameters
 * __required__
   * `site` - slug of site to filter to.
 * __optional__
   * `page` - current page of listings.  pages begin at '1'
   * `per_page` - number of broadcasts to display per page.  max 50, defaults to 25
   * `broadcast_id` - id of broadcast you wish to limit list to.
   * `video_id` - id of video you wish to limit list to.  _note this is not fully supported yet_.
   * `section_id` - id of section you wish to limit list to
   * `id` - id of playlist - useful if you only want to get details of a single playlist
   * `title` - title of playlist.  useful for searches, as this accepts incomplete titles and returns all matches.
   * `sort_by` - data field to use to sort.  allowed fields are id, title.  defaults to title.
   * `sort_dir` - direction of sort.  allowed values are 'asc' (ascending) and 'desc' (descending).  defaults to asc.

##### Returned object
 * `item_count` - Number of elements total (based on query parameters).
 * `per_page` - Number of elements on this page.  Will typically match what was passed, unless an invalid value was passed.
 * `page` - Current page of results.
 * `num_pages` - Total number of pages.
 * `sort_by` - Field that list is sorted by.
 * `sort_dir` - Direction that list is sorted.  Will always be "ASC" or "DESC".
 * `id` - Matches what was originally passed.  Blank if not passed.
 * `title` - Matches what was originally passed.  Blank if not passed.
 * `broadcast_id` - Matches what was originally passed.  Blank if not passed.
 * `video_id` - Matches what was originally passed.  Blank if not passed.
 * `site` - Matches what was originally passed.  Blank if not passed.
 * `playlists` - list of playlist objects, in the following format:
   * `id` - id of playlist.
   * `section_id` - id of section that playlist is assigned to.
   * `title` - title of playlist.
   * `description` - description of playlist.

### Listing Video Sources
To get a list of video sources, use the following endpoint:
`http://<cms domain>/api/client/videoSource`

##### Returned object
 * `id` - id of the video source.
 * `serial_number` - Serial number of the video source.
 * `description` - Description of the video source.
 * `date_registered` - Date the video source was registered.
 * `live_view_embed` - URL for live view.
 * `chat_room_jid` - Chat information.

### Listing Video Sources By Broadcast
To get a list of video sources, use the following endpoint:
`http://<cms domain>/api/client/videoSource/findByBroadcast?id=<broadcast_id>`

##### Accepted parameters
   * `id` - id of the broadcast you would like to search for.

##### Returned object
 * `id` - id of the video source.
 * `serial_number` - Serial number of the video source.
 * `description` - Description of the video source.
 * `date_registered` - Date the video source was registered.
 * `live_view_embed` - URL for live view.
 * `chat_room_jid` - Chat information.

### Listing Video Sources By Serial Number
To get a list of video sources, use the following endpoint:
`http://<cms domain>/api/client/videoSource/findBySerialNumber?serial_number=<serial_number>`

##### Accepted parameters
   * `serial_number` - Serial number of the video source you would like to search for.

##### Returned object
 * `id` - id of the video source.
 * `serial_number` - Serial number of the video source.
 * `description` - Description of the video source.
 * `date_registered` - Date the video source was registered.
 * `live_view_embed` - URL for live view.
 * `chat_room_jid` - Chat information.

### Listing Video Sources By Site
To get a list of video sources, use the following endpoint:
`http://<cms domain>/api/client/videoSource/findBySite?site_id=<site_id>`

##### Accepted parameters
   * `site_id` - id of the site you would like to see the associated video sources for.

##### Returned object
 * `id` - id of the video source.
 * `serial_number` - Serial number of the video source.
 * `description` - Description of the video source.
 * `date_registered` - Date the video source was registered.
 * `live_view_embed` - URL for live view.
 * `chat_room_jid` - Chat information.

### Listing Video Source Schedules
To get a list of video source schedules, use the following endpoint:
`http://<cms domain>/api/client/videoSourceSchedule`

##### Accepted parameters
   * `ids` - Id of the video source schedule you would like to search for.
   * `sites` - Id or Slug of the site you would like the video source schedules for.
   * `customers` - Id for the customer you would like the video source schedules for.
   * `sections` - Id for the section you would like the video source schedules for.
   * `video_source_ids` - Id of the video source you would like the video source schedules for.
   * `broadcast_title_template` - Title or partial title of the video source schedule.
   * `date_span` - Date span you would like to return the schedule list for. If no date_span set then will return schedules for the current day.
   * `production_automation_enabled` - _Boolean_ value for the video source schedule to have the broadcasts produced by the AI camera solution.
   * `game_detection_enabled` - _Boolean_ value for the video source schedule to use the AI solution to detect when an individual broadcast should start and stop.

##### Returned object
 * `page` - Current page of results.
 * `num_pages` - Total number of pages.
 * `per_page` - Number of elements on this page.  Will typically match what was passed, unless an invalid value was passed.
 * `item_count` - Number of elements total (based on query parameters).
 * `sort_by` - Field that list is sorted by.
 * `sort_dir` - Direction that list is sorted.  Will always be "ASC" or "DESC".
 * `date_span` - _Obj_ date from and to.
    * `from` - _String_ date from for the returned schedules.
    * `to` - _String_ date to for the returned schedules.
 * `video_source_schedules` - _Array_ list of schedule objects with the following format:
    * `id` - _Int_ id of the video source schedule.
    * `broadcast_title_template` - _String_ Title to be used for any broadcast created during the scheduled time.
    * `expected_duration` - Estimated run time of the scheduled event.
    * `video_source_id` - _Int_ ID for the video source that needs to stream the event.
    * `date` - DateTime object for the scheduled start.
    * `timezone` - Timezone designated for the video source schedule.
    * `site_id` - _Int_ site id of the site that will own the broadcast.
    * `section_id` -  _Int_ section id broadcast will be assigned to.
    * `section_title` -  _String_ section title broadcast will be assigned to.
    * `game_detection_enabled` - _Boolean_ for turning individual game detection on or off.
    * `production_automation_enabled` - _Boolean_ for turning automated production on or off.
    * `end_mode` - _Enum_ (game_detection or schedule) to decide when the video source should stop streaming.
    * `large_image` - _String_ url to poster image set as the site default (large version)
    * `medium_image` - _String_ url to poster image set as the site default (medium version)
    * `small_image` - _String_ url to poster image set as the site default (small version)
    * `current_broadcast` - Broadcast object for the current streaming broadcast for the schedule:
        * `id` - id of the broadcast.
        * `site` - slug of the site the broadcast is associated with.
        * `site_id` - id of the site the broadcast is associated with.
        * `site_title` - title of the site the broadcast is associated with.
        * `section_id` - id of the section the broadcast is associated with.
        * `section_title` - title of the section the broadcast is associated with.
        * `title` - title of the broadcast.
        * `description` - description of the broadcast.
        * `template_id` - _Int_ Template ID that the broadcast uses
        * `template_data` - _Dict_ Template data that the broadcast uses. Will be false if template_id is null
        * `date` - _DateTime_ date that broadcast is scheduled.  note that it is set to the UTC timezone.
        * `timezone` - _String_ timezone that is assigned to the broadcast
        * `expected_duration` - _Int_ expected duration of broadcast in seconds
        * `status` - _String_ status of broadcast.
        * `hidden` - _Boolean_ if the broadcast should be hidden from the user
        * `embed_code` - _String_ HTML code to use to embed the broadcast into a webpage (uses an iframe HTML element)
        * `region_blocking` - _Boolean_ if broadcast has geoblocking rules
        * `domain_blocking` - _Boolean_ if broadcast has domain blocking rules (whitelist and/or blacklist)
        * `shared_sites` - _Array_ list of site slugs (_String_) of sites that this broadcast is shared with
        * `download_url` - _String_ url to start the download process (blank if video is not available for download)
        * `require_login` - _String_ whether the broadcast requires login (or is PPV). Expected values: "no", "login", "ppv"
        * `default_video_source` - id of the video source to produce the video.

 * If no currently streaming broadcast returned and before the schedule date - `modalMessage` - "The scheduled event will start on <videoSourceSchedule['date']>"
 * If no currently streaming broadcast returned and after the schedule date - `modalMessage` - "The scheduled events have concluded"
 * If no currently streaming broadcast returned but during scheduled time - `modalMessage` - "The scheduled broadcast is currently unavailable at this time"

### Listing Video Source Schedule's Current Broadcast
To get a list of video source schedules, use the following endpoint:
`http://<cms domain>/api/client/videoSourceSchedule/currentBroadcast?id=<videoSourceSchedule_id>`

##### Returned object If Streaming
 * `id` - _Int_ id of current broadcast.

##### Returned object If Not Streaming
 * `message` - _String_ Message stating that the currently scheduled broadcast is unavailable.

### Listing User Data 
To get a user's data, use the following endpoint:
`http://<cms domain>/api/client/identity/loginId?VVSESS=<VVSESS_session_cookie>`

##### Returned object If Not Streaming
 * `ID` - ID of the user.
 * `Provider` - _string_ name of the login provider.
 * `UserName` - _string_ name of the user.

***
## Supported write requests
+ [Broadcasts](#markdown-header-broadcasts)
+ [Sections](#markdown-header-sections)
+ [Playlists](#markdown-header-playlists)
+ [Video Source Schedules](#markdown-header-video-source-schedules)

### Broadcasts
+ [Create](#markdown-header-create-new-broadcast)
+ [Update](#markdown-header-update-existing-broadcast)
+ [Delete](#markdown-header-delete-existing-broadcast)
+ [Export](#markdown-header-export-broadcast)
+ [Assign Playlist](#markdown-header-assign-playlist)
+ [Remove Playlist](#markdown-header-remove-playlist)
+ [Upload Poster Image](#markdown-header-upload-poster-image)

#### Create new broadcast
Creating a new broadcast requires that the information passed to the api be in POST rather than GET.  note that the api_key and signature are still passed as query parameters (see section above about [signature generation](#markdown-header-signature-generation)), and that the post body should contain a json formatted string with the parameters to set to the new broadcast.

The endpoint for the call is:
`http://<cms domain>/api/client/broadcast/create`

##### Accepted parameters
 * __required__
   * `site` - slug of site to assign broadcast to.  note that if the api user does not have permission to create broadcasts on the given site, an error will be produced.
   * `title` - title of the broadcast
   * `contact_name` - Full name of the individual responsible for the broadcast for support to contact in the case of an issue.
   * `contact_phone` - Phone number of the individual responsible for the broadcast for support to contact in the case of an issue (not required if contact_sms is provided).
   * `contact_sms` - SMS number of the individual responsible for the broadcast for support to contact in the case of an issue (not required if contact_phone is provided).
   * `contact_email` - Email of the individual responsible for the broadcast for support to contact in the case of an issue.
 * __optional__
   * `date` - date of broadcast.  Will default to current time.
   * `timezone` - allows you to specify what timezone this date refers to.  will default to the UTC timezone.  For a list of accepted timezones, see the [Supported Timezones](#markdown-header-supported-timezones) api call.
   * `description` - html formatted text for the description of the broadcast.
matches.
   * `section_id` - id of section to assign broadcast to.  will default to 'General'.
   * `expected_duration` - expected duration of broadcast in seconds
   * `default_video_source` - id of the video source you wish to schedule the broadcast for

_note that any fields provided that are not in the list or approved by the database will be ignored_

##### Response object
 * `success` - true or false depending on data provided
 * if `success` is false:
   * `errors` - list of errors that should be corrected before the new broadcast will be accepted by the api
 * if `success` is true:
   * `broadcast` - list of broadcast objects, in the following format:
     * `id` - id of broadcast
     * `section_id` - section id broadcast is assigned to
     * `title` - title of broadcast
     * `description` - HTML formatted description of broadcast
     * `date` - date that broadcast is scheduled.  note that it is set to the UTC timezone.
     * `expected_duration` - expected duration of broadcast in seconds
     * `status` - status of broadcast.
     * `embed_code` - HTML code to use to embed the broadcast into a webpage.
     * `large_image` - url to poster image uploaded to broadcast (large version)
     * `medium_image` - url to poster image uploaded to broadcast (medium version)
     * `small_image` - url to poster image uploaded to broadcast (small version)

#### Update existing broadcast
Updating an existing broadcast requires that the information passed to the api be in POST rather than GET (as with the create operation).  note that the api_key and signature are still passed as query parameters (see section above about [signature generation](#markdown-header-signature-generation)), and that the post body should contain a json formatted string with the parameters to set to the broadcast.

The endpoint for the call is:
`http://<cms domain>/api/client/broadcast/update`

##### Accepted parameters
 * __required__
   * `site` - slug of site to assign broadcast to.  note that if the api user does not have permission to create broadcasts on the given site, an error will be produced.
   * `id` - id of the broadcast that you wish to update
 * __optional__ - _these fields will not be modified in any way if not passed_
   * `title` - title of the broadcast
   * `date` - date of broadcast.
   * `timezone` - allows you to specify what timezone this date refers to.  For a list of accepted timezones, see the [Supported Timezones](#markdown-header-supported-timezones) api call.
   * `description` - html formatted text for the description of the broadcast.
matches.
   * `section_id` - id of section to assign broadcast to.
   * `expected_duration` - expected duration of broadcast in seconds

_note that any fields provided that are not in the list or approved by the database will be ignored_

##### Response object
 * `success` - true or false depending on data provided
 * if `success` is false:
   * `errors` - list of errors that should be corrected before the broadcast modifications will be accepted by the api
 * if `success` is true:
   * `broadcast` - list of broadcast objects, in the following format:
     * `id` - id of broadcast
     * `section_id` - section id broadcast is assigned to
     * `title` - title of broadcast
     * `description` - HTML formatted description of broadcast
     * `date` - date that broadcast is scheduled.  note that it is set to the UTC timezone.
     * `expected_duration` - expected duration of broadcast in seconds
     * `status` - status of broadcast.
     * `embed_code` - HTML code to use to embed the broadcast into a webpage.
     * `large_image` - url to poster image uploaded to broadcast (large version)
     * `medium_image` - url to poster image uploaded to broadcast (medium version)
     * `small_image` - url to poster image uploaded to broadcast (small version)

#### Delete existing broadcast
Deleting an existing broadcast requires that the information passed to the api be in POST rather than GET (as with the create & update operations).  note that the api_key and signature are still passed as query parameters (see section above about [signature generation](#markdown-header-signature-generation)), and that the post body should contain a json formatted string with the parameters to set to the broadcast.

The endpoint for the call is:
`http://<cms domain>/api/client/broadcast/delete`

##### Accepted parameters
 * __required__
   * `site` - slug of site to assign broadcast to.  note that if the api user does not have permission to create broadcasts on the given site, an error will be produced.
   * `id` - id of the broadcast that you wish to delete

__Note that this operation cannot be undone.  Deleting a broadcast will also delete any archived video content attached to it.__

##### Response object
 * `success` - true or false depending on data provided
 * if `success` is false:
   * `errors` - list of errors that should be corrected before the broadcast can be deleted.

#### Export broadcast
Exporting a broadcast requires that the information passed to the api be in POST rather than GET (as with the create operation). note that the api_key and signature are still passed as query parameters (see section above about signature generation), and that the post body should contain a json formatted string with the parameters to set to the broadcast.

The endpoint for the call is:
`http://<cms domain>/api/client/broadcast/export`

##### Accepted parameters
 * __required__
   * `site` - slug of site used to make request.  note that the api user must have permission to manage the broadcasts under the site or an error will be returned.
   * `id` - id of the broadcast that you wish to export
 * __optional__ 
   * `emails` - list of emails which should recieve the export result when it completes

##### Response object
 * `success` - always true (if no errors occure)
 * `data` - data object
   * `emails` - string of email address(es) which will recieve the export when it completes
   * `grid` - string options used to make the export request
   * `user` - id of the user making the export request

#### Assign playlist
Since a broadcast can be assigned to multiple playlists, use the following endpoint to assign a broadcast to a playlist:
`http://<cms domain>/api/client/broadcast/assignplaylist`

_note that unlike the create, update, and delete operations, this api call accepts only GET parameters_

##### Accepted parameters
 * __required__
   * `site` - slug of site that broadcast and playlist are associated with
   * `id` - id of broadcast to assign
   * `playlist_id` - id of playlist to receive broadcast's assignment.
 * _note that an error will be thrown on the following input:_
   * if the api user doesn't have access to the given `site`
   * if the broadcast cannot be resolved based on the given `id` and `site` (doesn't exist or is not assigned to the given `site`)
   * if the playlist cannot be resolved based on the given `playlist_id` and `site` (doesn't exist or is not assigned to the given `site`)

##### Response object (if the above errors do not occur)
 * `success` - always true


#### Remove playlist
Use the following endpoint to remove a broadcast from a playlist:
`http://<cms domain>/api/client/broadcast/removeplaylist`

_note that unlike the create, update, and delete operations, this api call accepts only GET parameters_

##### Accepted parameters
 * __required__
   * `site` - slug of site that broadcast and playlist are associated with
   * `id` - id of broadcast to assign
   * `playlist_id` - id of playlist to receive broadcast's assignment.
 * _note that an error will be thrown on the following input:_
   * if the api user doesn't have access to the given `site`
   * if the broadcast cannot be resolved based on the given `id` and `site` (doesn't exist or is not assigned to the given `site`)
   * if the playlist cannot be resolved based on the given `playlist_id` and `site` (doesn't exist or is not assigned to the given `site`)

##### Response object (if the above errors do not occur)
 * `success` - always true

#### Upload poster image
Uploading an image to the api requires that the POST body contain __only__ the __base64 encoded__ contents of the image file.  note that the api_key and signature are still passed as query parameters (see section above about [signature generation](#markdown-header-signature-generation)) __as are__ the parameters below.

The endpoint for the call is:
`http://<cms domain>/api/client/broadcast/poster`

##### Accepted parameters
 * __required__
   * `site` - slug of site to assign broadcast to.  note that if the api user does not have permission to create broadcasts on the given site, an error will be produced.
   * `id` - id of the broadcast that you want to attach the new image to
   * `filename` - name of the image file.

##### Response object
 * `success` - true or false depending on outcome of operation
 * if `success` is false:
   * `errors` - list of errors that should be corrected before the broadcast can be deleted.

_you will be able to get the resultant images by executing a request to the [List Broadcast](#markdown-header-listing-broadcasts) api call.  Get the specific broadcast by supplying the `id` of the broadcast._

### Video Source Schedules
+ [Create](#markdown-header-create-new-video-source-schedule)
+ [Update](#markdown-header-update-existing-video-source-schedule)
+ [Delete](#markdown-header-delete-existing-video-source-schedule)

#### Create new video source schedule
Creating a new video source schedule requires that the information passed to the api be in POST rather than GET.  note that the api_key and signature are still passed as query parameters (see section above about [signature generation](#markdown-header-signature-generation)), and that the post body should contain a json formatted string with the parameters to set to the new video source schedule.

The endpoint for the call is:
`http://<cms domain>/api/client/videoSourceSchedule/create`

##### Accepted parameters
 * __required__
   * `site` - id or slug of site to assign broadcast to.  note that if the api user does not have permission, an error will be produced.
   * `broadcast_title_template` - title of the broadcasts created by the video source schedule.
   * `date` - dateTime you would like the schedule to start streaming.
   * `timezone` - string. time zone in which the broadcast will take place.
   * `expected_duration` - expected amount of time (in seconds) the camera should be streaming on the scheduled day.
   * `video_source_id` - id of the video source the schedule needs to be set for.
   * `section` - id or title of the section the broadcasts created should be listed under.
   * `game_detection_enabled` - boolean, default true, for whether individual game detection should be turned on for the scheduled event.
   * `end_mode` - string. Either "game_detection", which will allow the camera to detect the end of the last game and shut off, or "schedule", which will shut the camera off after the expected duration.
   * `production_automation_enabled` - boolean, default true, for whether you would like the automated production truck to run on this video source for this scheduled time.


_note that any fields provided that are not in the list or approved by the database will be ignored_

##### Response object
 * if creation is successful:
   * `success` - true.
   * `schedule` - video source schedule object.
       * `id` - Int id of the video source schedule.
       * `broadcast_title_template` - String Title to be used for any broadcast created during the scheduled time.
       * `date` - DateTime object for the scheduled start.
       * `timezone` - string. time zone in which the broadcast will take place.
       * `expected_duration` - Estimated run time of the scheduled event in seconds.
       * `site_id` - Int site id of the site that will own the broadcast.
       * `video_source_id` - Int ID for the video source that needs to stream the event.
       * `section_id` -  Int section id broadcast will be assigned to
       * `game_detection_enabled` - Bool for turning individual game detection on or off.
       * `production_automation_enabled` - Bool for turning automated production on or off.
       * `end_mode` - Enum (game_detection or schedule) to decide when the video source should stop streaming.
 * if creation is unsuccessful:
   'exception' - error message stating why the schedule was not created. 

#### Update existing video source schedule
Updating an existing video source schedule requires that the information passed to the api be in POST rather than GET. note that the api_key and signature are still passed as query parameters (see section above about [signature generation](#markdown-header-signature-generation)), and that the post body should contain a json formatted string with the parameters to set to the video source schedule.

The endpoint for the call is:
`http://<cms domain>/api/client/videoSourceSchedule/update`

##### Accepted parameters
 * __required__
   * `site` - id or slug of site to assign broadcast to.  note that if the api user does not have permission to create broadcasts on the given site, an error will be produced.
   * `id` - id of the schedule that you wish to update
 * __optional__ - _these fields will not be modified in any way if not passed_
   * `broadcast_title_template` - title of the broadcasts created
   * `date` - dateTime of schedule start.
   * `timezone` - string. time zone in which the broadcast will take place.
   * `section` - id or title of section to assign created broadcasts to.
   * `expected_duration` - expected duration of schedule in seconds.
   * `game_detection` - bool for game detection on or off.
   * `end_mode` - enum (game_detection or schedule) for how to handle turning the camera off after the schedule. game_detection - automated check for last game ending or schedule - end after expected_duration is met.
   * `production_automation_enabled` - bool for automated production on or off.

##### Response object
 * if creation is successful:
   * `success` - true.
   * `schedule:` - video source schedule object.
       * `id` - Int id of the video source schedule.
       * `broadcast_title_template` - String Title to be used for any broadcast created during the scheduled time.
       * `date` - DateTime object for the scheduled start.
       * `timezone` - string. time zone in which the broadcast will take place.
       * `expected_duration` - Estimated run time of the scheduled event in seconds.
       * `site_id` - Int site id of the site that will own the broadcast.
       * `video_source_id` - Int ID for the video source that needs to stream the event.
       * `section_id` -  Int section id broadcast will be assigned to
       * `game_detection_enabled` - Bool for turning individual game detection on or off.
       * `production_automation_enabled` - Bool for turning automated production on or off.
       * `end_mode` - Enum (game_detection or schedule) to decide when the video source should stop streaming.
 * if update is unsuccessful:
   'exception' - error message stating why the schedule was not updated.

#### Delete existing video source schedule
Deleting an existing video source schedule requires that the information passed to the api be in POST rather than GET.  note that the api_key and signature are still passed as query parameters (see section above about [signature generation](#markdown-header-signature-generation)), and that the post body should contain a json formatted string with the parameters to set to the video source schedule.

The endpoint for the call is:
`http://<cms domain>/api/client/videoSourceSchedule/delete`

##### Accepted parameters
 * __required__
   * `site` - slug of site to assign schedule to.  note that if the api user does not have permission to create schedules on the given site, an error will be produced.
   * `id` - id of the schedule that you wish to delete

__Note that this operation cannot be undone.__

##### Response object
 * if schedule is successfully deleted:
   * `success` - true.
   * `deleted_schedule_id` - ID sent in POST for the schedule that was deleted.
 * if deletion fails:
   * `errors` - error message.


# Authentication API #

The CMS supports JWT based authentication to allow users to pass an unexpired authorization token to access the CMS. To obtain a JWT access token you will use the following endpoints.

## Usage ##

The endpoint for all requests starts: https://auth-dev.platypusgranola.com/api/v1


### Endpoints
+ [Register](#markdown-header-register-new-user)
+ [Login](#markdown-header-login-existing-user)
+ [Reset Password](#markdown-header-reset-password)
+ [Refresh Token](#markdown-header-refresh-token)
+ [Google Sign In](#markdown-header-google-sign-in)
+ [Facebook Sign In](#markdown-header-facebook-sign-in)
+ [Link Google Account](#markdown-header-link-google-account)
+ [Link Facebook Account](#markdown-header-link-facebook-account)

#### Register new user
Registering a new user requires that the information passed to the api be in POST.

The endpoint for the call is:
`https://auth-dev.platypusgranola.com/api/v1/register`

##### Accepted parameters
 * __required__
   * `user` - email the user is registering with
   * `password` - password the user is registering with

_note that any fields provided that are not in the list or approved by the database will be ignored_

##### Response object
 * if user already exists:
   * `errors` - array of errors that show the reason for failure
     * `statusCode` - error status code
     * `error` - error type
     * `message` - error message
 * if no user exists:
   * `data` - list of broadcast objects, in the following format:
     * `refreshToken` - JWT token used to retrieve new access tokens
     * `accessToken` - JWT token used to access content and functionality

#### Login existing user
Login for an  existing user requires the same information to be passed in POST like register

The endpoint for the call is:
`https://auth-dev.platypusgranola.com/api/v1/login`

##### Accepted parameters
 * __required__
   * `user` - email the user registered with
   * `password` - password the user registered with

_note that any fields provided that are not in the list or approved by the database will be ignored_

##### Response object
 * if user does not exist or incorrect info passed:
   * `errors` - array of errors that show the reason for failure
     * `statusCode` - error status code
     * `error` - error type
     * `message` - error message
 * if user exists and login is successful:
   * `data` - list of broadcast objects, in the following format:
     * `refreshToken` - JWT token used to retrieve new access tokens
     * `accessToken` - JWT token used to access content and functionality

#### Reset Password
Resetting a password for an existing user requires that the information passed to the api be in POST as well as a non expired access token sent as the authorization header.

The endpoint for the call is:
`https://auth-dev.platypusgranola.com/api/v1/resetPassword`

##### Accepted parameters
 * __required__
   * `user` - email the user registered with
   * `newPassword` - password the user would like to start using
 * __optional__
   * `password` - current password the user registered with. Is optional if user registered with social media account

_note that if registered with social media account no password is created which makes password optional for those scenarios_

##### Response object
 * if user does not exist or incorrect info passed:
   * `errors` - array of errors that show the reason for failure
     * `statusCode` - error status code
     * `error` - error type
     * `message` - error message
 * if user exists and password reset was successful:
   * `data` - list of broadcast objects, in the following format:
     * `refreshToken` - JWT token used to retrieve new access tokens
     * `accessToken` - JWT token used to access content and functionality

#### Refresh Token
Refreshing an access token requires passing a non expired refresh token sent as the authorization header.
This endpoint will return a new access token and refresh token as we revoke tokens when they are exchanged for new ones. 

The endpoint for the call is:
`https://auth-dev.platypusgranola.com/api/v1/refreshToken`

##### Response object
 * if invalid refresh token is provided:
   * `errors` - array of errors that show the reason for failure
     * `statusCode` - error status code
     * `error` - error type
     * `message` - error message
 * if a valid refresh token is passed:
   * `data` - list of broadcast objects, in the following format:
     * `refreshToken` - JWT token used to retrieve new access tokens
     * `accessToken` - JWT token used to access content and functionality

#### Google Sign In
This route will open the google oauth screen to allow a user to either register or sign in with their google account.
_note that if registering with google the user will need to reset their password while signed in to utilize 1st party login_

The endpoint for the call is:
`https://auth-dev.platypusgranola.com/api/v1/google`

##### Response object
 * if google sign in failed:
   * `errors` - array of errors that show the reason for failure
     * `statusCode` - error status code
     * `error` - error type
     * `message` - error message
 * if sign in was successul:
   * `data` - list of broadcast objects, in the following format:
     * `refreshToken` - JWT token used to retrieve new access tokens
     * `accessToken` - JWT token used to access content and functionality

#### Facebook Sign In
This route will open the facebook oauth screen to allow a user to either register or sign in with their facebook account.
_note that if registering with facebook the user will need to reset their password while signed in to utilize 1st party login_

The endpoint for the call is:
`https://auth-dev.platypusgranola.com/api/v1/facebook`

##### Response object
 * if facebook sign in failed:
   * `errors` - array of errors that show the reason for failure
     * `statusCode` - error status code
     * `error` - error type
     * `message` - error message
 * if sign in was successful:
   * `data` - list of broadcast objects, in the following format:
     * `refreshToken` - JWT token used to retrieve new access tokens
     * `accessToken` - JWT token used to access content and functionality

#### Link Google Account
This route will open the google oauth screen to allow a user to sign in with google and link that account to their blueFrame account.
_note that if the user registered with google their account is already linked to blueFrame account_

The endpoint for the call is:
`https://auth-dev.platypusgranola.com/api/v1/linkGoogle?user_id=<user.id>`

##### Response object
 * if user does not exist or incorrect info passed:
   * `errors` - array of errors that show the reason for failure
     * `statusCode` - error status code
     * `error` - error type
     * `message` - error message
 * if user exists and account was successfully linked:
   * `data` - list of broadcast objects, in the following format:
     * `refreshToken` - JWT token used to retrieve new access tokens
     * `accessToken` - JWT token used to access content and functionality

#### Link Facebook Account
This route will open the facebook oauth screen to allow a user to sign in with facebook and link that account to their blueFrame account.
_note that if the user registered with facebook their account is already linked to blueFrame account_

The endpoint for the call is:
`https://auth-dev.platypusgranola.com/api/v1/linkFacebook?user_id=<user.id>`

##### Response object
 * if user does not exist or incorrect info passed:
   * `errors` - array of errors that show the reason for failure
     * `statusCode` - error status code
     * `error` - error type
     * `message` - error message
 * if user exists and account was successfully linked:
   * `data` - list of broadcast objects, in the following format:
     * `refreshToken` - JWT token used to retrieve new access tokens
     * `accessToken` - JWT token used to access content and functionality

#### User Information
This route will return user information if passed a valid access token.

The endpoint for the call is:
`https://auth-dev.platypusgranola.com/api/v1/me`

##### Response object
 * if user does not exist or invalid token passed:
   * `errors` - array of errors that show the reason for failure
     * `statusCode` - error status code
     * `error` - error type
     * `message` - error message
 * if user exists and provided a valid access token:
   * `data` - list of broadcast objects, in the following format:
     * `user_id` - Id for the user the access token was issued to
     * `user_email` - Email for the user the access token was issued to