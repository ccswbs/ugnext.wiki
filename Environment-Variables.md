<h2>Where to find environment variable values.</h2>

All the values can be found on Netlify (Note: This will require you to have
access to the ugnext Netlify deploy).

<h2>Adding a new environment variable.</h2>

Sometimes you may need to add a new environment variable, when doing so be sure
to follow the steps below.

<ul>
  <li>
    Use a descriptive name for the variable. Enivironment variables must always
    be in all UPPER_SNAKE_CASE and should reveal the intent behind it's usage.
  </li>
  <li>
    Determine if the variable is meant to be secret. If you aren't sure, ask the
    team or treat it as if it is secret.
    <ul>
      <li>
        If yes, then take extra caution, you MUST only ever use the variable in
        server side code. Secrets <strong>MUST NEVER</strong> begin with
        NEXT_PUBLIC.
      </li>
      <li>
        If no, then determine if that variable needs to be exposed to the
        browser. If it does, then that variable must begin with NEXT_PUBLIC
      </li>
    </ul>
  </li>
  <li>Inform the team about the variable.</li>
  <li>
    Update all appropriate environments with the new variable if it is required.
    Environments that would need to be updated are:
    <ul>
      <li>Netlify</li>
      <li>ugnext Azure Pipeline</li>
      <li>ugnext-playwright Azure Pipeline</li>
    </ul>
  </li>
  <li>Update the table below. Keep in mind that secrets should never have a default value.</li>
</ul>

<h2>All Environment Variables</h2>

<table>
  <tr>
    <th>Variable</th>
    <th>Purpose</th>
    <th>Required</th>
    <th>Secret</th>
    <th>Default Value</th>
  </tr>
  <tr>
    <td>DRUPAL_CLIENT_ID</td>
    <td>The Client ID for the Drupal (Content Hub) GraphQL API.</td>
    <td>Yes</td>
    <td>Yes</td>
    <td></td>
  </tr>
  <tr>
    <td>DRUPAL_PREVIEW_SECRET</td>
    <td>The secret used by Drupal to enter into Draft mode.</td>
    <td>Only for production builds.</td>
    <td>Yes</td>
    <td></td>
  </tr>
  <tr>
    <td>DRUPAL_REVALIDATE_SECRET</td>
    <td>The secret used by Drupal to revalidate pages.</td>
    <td>Only for production builds.</td>
    <td>Yes</td>
    <td></td>
  </tr>
  <tr>
    <td>FONTAWESOME_PACKAGE_TOKEN</td>
    <td>
      The API token for retrieving University of Guelph's custom FontAwesome NPM
      package
    </td>
    <td>Yes</td>
    <td>Yes</td>
    <td></td>
  </tr>
  <tr>
    <td>NEXT_PUBLIC_DRUPAL_BASE_URL</td>
    <td>
      The base URL for the Drupal Backend. Typically this will be either the
      live Content Hub or a multidev
    </td>
    <td>No</td>
    <td>No</td>
    <td>https://api.liveugconthub.uoguelph.dev</td>
  </tr>
  <tr>
    <td>NEXT_PUBLIC_GTM_ID</td>
    <td>The Google Tag Manager ID that will be used in production.</td>
    <td>No</td>
    <td>No</td>
    <td></td>
  </tr>
  <tr>
    <td>NEXT_PUBLIC_GTM_ID_DEV</td>
    <td>The Google Tag Manager ID that will be used in development.</td>
    <td>No</td>
    <td>No</td>
    <td></td>
  </tr>
  <tr>
    <td>DRUPAL_API_KEY</td>
    <td>
      The API key used to authenticate GraphQL requests made to Drupal/Content
      Hub.
    </td>
    <td>Yes</td>
    <td>Yes</td>
    <td></td>
  </tr>
  <tr>
    <td>LDAP_BASE_DN</td>
    <td>Used for Profiles.</td>
    <td>Yes</td>
    <td>Yes</td>
    <td></td>
  </tr>
  <tr>
    <td>LDAP_BIND_DN</td>
    <td>Used for Profiles.</td>
    <td>Yes</td>
    <td>Yes</td>
    <td></td>
  </tr>
  <tr>
    <td>LDAP_PASSWORD</td>
    <td>Used for Profiles.</td>
    <td>Yes</td>
    <td>Yes</td>
    <td></td>
  </tr>
  <tr>
    <td>LDAP_URL</td>
    <td>Used for Profiles.</td>
    <td>Yes</td>
    <td>Yes</td>
    <td></td>
  </tr>
  <tr>
    <td>NEXT_PUBLIC_UNIWEB_URL</td>
    <td>Used for Profiles.</td>
    <td>Yes</td>
    <td>No</td>
    <td></td>
  </tr>
  <tr>
    <td>NEXT_PUBLIC_UNIWEB_CLIENT_NAME</td>
    <td>Used for Profiles.</td>
    <td>Yes</td>
    <td>No</td>
    <td></td>
  </tr>
  <tr>
    <td>HOME_ACTIVE_STORY_ID</td>
    <td>
      Used to determine which story is active on the homepage. See
      data/yaml/home/stories/ for more.
    </td>
    <td>No</td>
    <td>No</td>
    <td></td>
  </tr>
  <tr>
    <td>ALWAYS_SHOW_PUBLISHED_CONTENT</td>
    <td>
      This should only be set for a local dev server.
      
      By default, the development server will allow draft content from Drupal, but sometimes it can be useful to see exactly how content would appear in production.

      When set to "true", only published data will be retrieved from Drupal.
    </td>
    <td>No</td>
    <td>No</td>
    <td>false</td>
  </tr>
</table>
