All the values can be found on Netlify (Note: This will require you to have access to the ugnext Netlify deploy).

If a variable begins with NEXT_PUBLIC, this means that variable is exposed to the browser and can be accessed in front-end code.

You should assume that any variable not marked as NEXT_PUBLIC is a secret and therefore should only be used in server side code, and should be shared with other team members via a secure channel.

If you need to add your own env variable, be sure to update the table below and DO NOT mark it as NEXT_PUBLIC unless you are absolutely sure that it is safe to do so.
Never provide a default value for a non NEXT_PUBLIC variable.

<table>
  <tr>
    <th>Variable</th>
    <th>Purpose</th>
    <th>Required</th>
    <th>Default Value</th>
  </tr>
  <tr>
    <td>DRUPAL_CLIENT_ID</td>
    <td>The Client ID for the Drupal (Content Hub) GraphQL API.</td>
    <td>Yes</td>
    <td></td>
  </tr>
  <tr>
    <td>DRUPAL_PREVIEW_SECRET</td>
    <td>The secret used by Drupal to enter into Draft mode.</td>
    <td>Only for production builds.</td>
    <td></td>
  </tr>
  <tr>
    <td>DRUPAL_REVALIDATE_SECRET</td>
    <td>The secret used by Drupal to revalidate pages.</td>
    <td>Only for production builds.</td>
    <td></td>
  </tr>
  <tr>
    <td>FONTAWESOME_PACKAGE_TOKEN</td>
    <td>The API token for retrieving University of Guelph's custom FontAwesome NPM package</td>
    <td>Yes</td>
    <td></td>
  </tr>
  <tr>
    <td>NEXT_PUBLIC_DRUPAL_BASE_URL</td>
    <td>The base URL for the Drupal Backend. Typically this will be either the live Content Hub or a multidev</td>
    <td>No</td>
    <td>https://api.liveugconthub.uoguelph.dev</td>
  </tr>
  <tr>
    <td>NEXT_PUBLIC_GTM_ID</td>
    <td>The Google Tag Manager ID that will be used in production.</td>
    <td>No</td>
    <td></td>
  </tr>
  <tr>
    <td>NEXT_PUBLIC_GTM_ID_DEV</td>
    <td>The Google Tag Manager ID that will be used in development.</td>
    <td>No</td>
    <td></td>
  </tr>
  <tr>
    <td>DRUPAL_API_KEY</td>
    <td>The API key used to authenticate GraphQL requests made to Drupal/Content Hub.</td>
    <td>Yes</td>
    <td></td>
  </tr>
  <tr>
    <td>LDAP_BASE_DN</td>
    <td>Used for Profiles.</td>
    <td>Yes</td>
    <td></td>
  </tr>
  <tr>
    <td>LDAP_BIND_DN</td>
    <td>Used for Profiles.</td>
    <td>Yes</td>
    <td></td>
  </tr>
  <tr>
    <td>LDAP_PASSWORD</td>
    <td>Used for Profiles.</td>
    <td>Yes</td>
    <td></td>
  </tr>
  <tr>
    <td>LDAP_URL</td>
    <td>Used for Profiles.</td>
    <td>Yes</td>
    <td></td>
  </tr>
  <tr>
    <td>NEXT_PUBLIC_UNIWEB_URL</td>
    <td>Used for Profiles.</td>
    <td>Yes</td>
    <td></td>
  </tr>
  <tr>
    <td>NEXT_PUBLIC_UNIWEB_CLIENT_NAME</td>
    <td>Used for Profiles.</td>
    <td>Yes</td>
    <td></td>
  </tr>
  <tr>
    <td>HOME_ACTIVE_STORY_ID</td>
    <td>Used to determine which story is active on the homepage. See data/yaml/home/stories/ for more.</td>
    <td>No</td>
    <td></td>
  </tr>
  <tr>
    <td>ALWAYS_SHOW_PUBLISHED_CONTENT</td>
    <td>When set to "true", only published data will be retrieve from data sources. (ex. only published pages from Drupal, etc.)</td>
    <td>No</td>
    <td>false</td>
  </tr>
</table>
