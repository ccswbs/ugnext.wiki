All the values can be found on Netlify (Note: This will require you to have access to the ugnext Netlify deploy).

If a variable begins with NEXT_PUBLIC, this means that the variable is exposed to the browser and can be accessed in front-end code. When adding your own environment variables, NEVER start them with NEXT_PUBLIC if it is meant to be secret. Also, NEVER provide default values for variables that are meant to be secret.

If you aren't sure if a variable is meant to be secret, ask the team or treat it as if it is secret.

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
