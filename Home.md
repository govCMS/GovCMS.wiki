# GovCMS Developer Wiki

Welcome to the GovCMS developer wiki. This is a community maintained wiki which is curated by the GovCMS team at the Department of Finance. The goal is to use clear language, useful overviews, and supplement this with links to other resources.
<table>
    <tbody>
        <tr>
            <td>
                    <strong>Wiki purpose</strong>
            </td>
            <td>
                    <strong>Wiki guidelines</strong>
            </td>
        </tr>
        <tr>
            <td>
                <ul>
                    <li>Information about GovCMS the Drupal distribution.</li>
                    <li>Information about GovCMS the hosting platform (aka Lagoon).</li>
                    <li>Help for various platforms like Windows, Linux and MacOS.</li>
                    <li>Tips and troubleshooting information.</li>
                </ul>
            </td>
            <td>
                <ul>
                    <li>Try to <a href="http://asciiflow.com/">http://asciiflow.com</a> to draw diagrams.</li>
                    <li> Ironically avoid internal links and ToCs for now, because they break easily.</li>
                    <li>You can create issues in the<a href="https://github.com/govCMS/govCMS/issues"> issue queue</a> for quick feedback/updates. </li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>

# Finding resources

This page is useful to get a bird's eye view of the GovCMS digital landscape. Included here are:

* [Useful links](#useful-links)
* [Digital communication channels](#getting-help)
* [Git repositories and Docker Hub registry locations](#git-repositories-and-services)

## Useful links

Here are some quick links to get you to started:

* [Get support](https://www.govcms.support/support/login) for your existing site.
* [Contact GovCMS](https://www.govcms.gov.au/contact-us) about hosting.
* [SaaS FAQ](https://github.com/govCMS/govCMS/wiki/3.2-SaaS-FAQ)
* Learn about the [GovCMS Drupal 8](https://www.drupal.org/project/govcms8) and [GovCMS Drupal 7](https://www.drupal.org/project/govcms) distributions.
* Read about how the current [GovCMS platform was born](https://www.finance.gov.au/about-us/news/2018/announcement-new-service-provider-govcms).
* Get [GovCMS training](https://www.govcms.gov.au/support/govcms-training).
* Learn about the [Lagoon platform](https://docs.lagoon.sh/).
* Learn about [Drupal CMS](https://www.drupal.org).
* [How to export/import a Drupal database by Tyler Frankenstein](http://www.tylerfrankenstein.com/code/use-drush-export-import-drupal-mysql-database-dump-file)
* [Drupal Migration guide by Drupalize.me](https://drupalize.me/series/drupal-migrate) (full access requires a Drupalize.me membership)
* [Migration guide: 31 Days of Migrations](https://understanddrupal.com/31-days-of-migrations)

## Getting help

There are a number of communication channels to use both formal and informal. A variety of channels ensures that GovCMS users are able to share information easily.

* [Help desk](https://www.govcms.support/support/login) for existing customers
* [GovCMS on GovTeams](https://www.govteams.gov.au/register)
* [Drupal Slack](http://drupalslack.herokuapp.com/) (#australia-nz, #govcms)
* GovCMS Slack - join #govcms above and ask for an invite

## Git repos and services

The majority of public artifacts are found in either in Github or Docker Hub. This page section is not intended to be a complete list, it does not list obsolete services and repositories for example.

<table>
<tr><th>Category</th><th>Drupal 7</th><th>Drupal 8</th><th>Drupal 9 and 10</th></tr>
<tr>

</tr>
  <td>Status</td>
  <td>End of Life ❌</td>
  <td>End of Life ❌</td>
  <td>Active ✅</td>
<tr>
  <td>Templates</td>
  <td>
    <a href="https://github.com/govcms/govcms7-scaffold">SaaS D7</a><br />
    <a href="https://github.com/govcms/govcms7-scaffold-paas">PaaS D7</a>
  </td>
  <td>
    <a href="https://github.com/govcms/govcms8-scaffold">SaaS D8</a><br />
    <a href="https://github.com/govcms/govcms8-scaffold-paas">PaaS D8</a><br />
    <a href="https://github.com/govCMS/govCMS8_uikit_starter">UIKit starter theme</a>
  </td>

  <td>
<a href="https://github.com/govcms/scaffold">SaaS & PaaS</a>
</td>
</tr>
<tr>
  <td>Drupal distribution</td>
  <td>
    <a href="https://github.com/govCMS/govcms">GovCMS 7</a><br />
    &raquo; <a href="https://www.drupal.org/project/govcms">Drupal.org</a>
  </td>
  <td>
    <a href="https://github.com/govCMS/govcms8">GovCMS 8</a><br />
    &raquo; <a href="https://www.drupal.org/project/govcms8">Drupal.org</a>
  </td>
    <td>
    <a href="https://github.com/govCMS/govcms">GovCMS</a><br />
  </td>
</tr>
<tr>
  <td>Composer</td>
  <td>
  </td>
  <td>
    <a href="https://satis.govcms.gov.au">Satis</a> &raquo; <a href="https://github.com/govCMS/satis">Repo</a><br />
    <a href="https://satis.govcms.gov.au/whitelist">Satis whitelist</a><br />
    <a href="https://github.com/govCMS/scaffold-tooling">Scaffold assets</a><br />
    <a href="https://github.com/govCMS/require-dev">Scaffold dev assets</a>
  </td>
  <td><a href="https://github.com/govCMS/scaffold-tooling">Scaffold assets</a>
</td>
</tr>
<tr>
  <td>Docker</td>
  <td>
    <a href="https://github.com/govcms/govcmslagoon">GovCMS Lagoon</a><br />
     &raquo; <a href="https://hub.docker.com/u/govcmslagoon">Docker hub</a>
  </td>
  <td>
    <a href="https://github.com/govcms/govcms8lagoon">GovCMS Lagoon 8</a><br />
     &raquo; <a href="https://hub.docker.com/u/govcms8lagoon">Docker hub</a>
  </td>
  <td><a href="https://github.com/govcms/govcmslagoon">GovCMS Lagoon</a>
</td>
</tr>
</table>


