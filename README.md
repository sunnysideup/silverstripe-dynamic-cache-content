# Dynamic Cached Content for Silvertripe - cache whole site AND personalise it

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-dynamic-cache-content.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-dynamic-cache-content)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-dynamic-cache-content/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-dynamic-cache-content/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-dynamic-cache-content/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-dynamic-cache-content?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/dynamic-cache-content/version)](https://packagist.org/packages/sunnysideup/dynamic-cache-content)
[![License](https://poser.pugx.org/sunnysideup/dynamic-cache-content/license)](https://packagist.org/packages/sunnysideup/dynamic-cache-content)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/dynamic-cache-content/d/monthly)](https://packagist.org/packages/sunnysideup/dynamic-cache-content)

## TL;DR

*Why?*

In theory, it would be really nice to cache your entire website on a CDN.
In practice, this is problematic as sites often have one or two personalised messages on each page.

Secondly, with every page, we often load tons of content that is actually the same on every page (header, footer, menu).

By removing these two parts from the page load we should be able to cache the site entirely in the leanest possible way. This module then provides a way to reinject the removed bits to every page.

The overall goal here is not to make the cache lean. The overall goal is combine caching with personalised data.

Once this is possible, there is no reason for us to cache / load an identical footer on every page, so we just add that.

This means that a page load only loads the bits that are changing for each page.

*How?*

In your local storage, you have the universal content that is used on all pages (e.g. `navigation menu`) 
and user specific data (e.g. `welcome back Wendy`) and the code applies that to the page on load. 
After that the page will validate this information with the server (graphql call)
and update the page and local storage if the content has changed since the last page load.

On the server, you implement an interface (similar to the flush interface) to any class to show you how to
provide array items of keys (dom selectors) and values (html) that are returned when the graphql call is made.

Here is how to implement the module: 

### server side setup

#### identify personalised and universal data

1. Identify any personalised data in your html templates.
   If it is specific to that page (e.g. userform) - then it is outside of the scope here. Dont cache that page.
   If it is personalised but the same throughout the site (e.g. `Welcome back User` - shown on the header on every page)
   then follow steps below.

2. Identify parts that are the same on every page (e.g. menu, footer)

3. Replace the personalised data in the template with the non-personalised version - e.g. `Click here to login`.
   The template should have the content you would expect, for example, Google to index. Not, `hello $CurrentUser.FirstName`.
   Keep the containing tag and note the assocated selector (e.g. `#welcome-message`, `.my-message`).

4. For the universal data (e.g. footer or menu), also remove this from the your templates.
   However, again, keep the containing tag and note the associated selector (e.g. `#footer`),

5. You can now start to setup methods that return arrays of `selector` keys and their personalised values / universal values.
   This works as follows:

#### basic example

```php


class MyProvider implements SiteWideDataProviderInterface
{
    public static function resolvePersonalisedData(
        mixed $obj,
        array $args,
        array $context,
        mixed $info
    ): array
    {
        return [
            '#personal' => ['html' => Security::getCurrentUser()?->getTitle()],
            '#more' => ['class' => 'hide'],
            '.foo' => ['class' => 'show'],
        ];

    }

    public static function resolveUniversalData(
        mixed $obj,
        array $args,
        array $context,
        mixed $info
    ): array
    {
        return [
            '#main' => ['html' => '<p>Better content</p>'],
            'footer' => ['html' => '<h1>My Footer</h1>'],
        ];
    }
}
```

Here are some examples of how you can override provision of variables:

```php
class MyPageController extends PageController()
{
    public function IsFlush(): string
    {
        $owner = $this->getOwner();
        return $owner->request->getVar('flush') ? 'true' : '';
    }

    public function ActionForDynamicCaching(): string
    {
        $owner = $this->getOwner();
        return $owner->request->param('Actions') ?: '';
    }

    public function IDForDynamicCaching(): int
    {
        $owner = $this->getOwner();
        return $owner->request->param('ID') ?: 0;
    }

    public function OtherIDForDynamicCaching(): string
    {
        $owner = $this->getOwner();
        return $owner->request->param('OtherID') ?: '';
    }
}

```

### client side setup

At the bottom of your main `page.ss` file add:

```ss
<script>
<% include Sunnysideup/DynamicCacheContent/ApplyJS %>
</script>
```

This will include a small bit of JS that applies the universal and personalised content to every page as it loads.

### caching setup

You can now turn on `CDN` caching for your pages in the usual way and see if they load any faster than before. 

### does this actually work?

Please try it and see for yourself. Any feedback appreciated. 

### clearing the cache

run `?flush=all`

You can also extends `function IsFlush` in the PageController and set it to return 'true' to ensure data is removed.


### Adding SecurityID for forms

If you add this to your Silverstripe template, it will automatically get a nice SecurityID.

```html
<form class="enable-after-adding-security-id" action="foo/bar" method="post" disabled="disabled">
    <input type="hidden" name="SecurityID" value=""/>
    <button type="submit">
        do something
    </button>
</form>

```

After the JS runs, it will be:

```html
<form class="enable-after-adding-security-id" action="foo/bar" method="post">
    <input type="hidden" name="SecurityID" value="12341231232132" />
    <button type="submit">
        do something
    </button>
</form>

```

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/dynamic-cache-content
```

### Configuration

In the `_config` folder you will find the `dynamic-cache-content.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `dynamic-cache-content.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions.
See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects.
Please contact us if you like to find out more: [www.sunnysideup.co.nz](https://www.sunnysideup.co.nz).
For example, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Looking for Silverstripe Modules?

To find other modules, please visit [ssmods.com](https://ssmods.com/).
