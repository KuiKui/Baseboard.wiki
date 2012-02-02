Edit config/config.yml

## General

```yaml
workdays: [1, 2, 3, 4, 5]
holidays: ['25/12/12']
basecampRefreshInterval: 180
hudsonRefreshInterval: 300
showAvailableTeammates:  false
fitScreen: true
defaultFontSize: 20
maxFontSize: 27
```

* __workdays__: days of the week you're working on your projects
* __holidays__: list of holidays
* __basecampRefreshInterval__: interval for polling basecamp api (in seconds)
* __hudsonRefreshInterval__: interval for polling hudson test server
* __showAvailableTeammates__: sets whether available teammates panel is displayed or not
* __fitScreen__: sets whether the baseboard expands vertically to fill screen
* __defaultFontSize__: if fitScreen is false, defines the default font size (in px)
* __maxFontSize__: if fitScreen is true, defines the max font size (in px)


## Projects

```yaml
ProjectName:
  basecamp-url: 'https://xxx.basecamphq.com/'
  basecamp-token: your_basecamp_token 
  basecamp-id: your_project_basecamp_id
  hudson-url: 'http://your_hudson_server/api/'
  hudson-jobs: ['job1', 'job2']
  bug-todolist-name: 'bug'
  display: 'onlyOnActivity'
```

* __ProjectName__: project name displayed on baseboard interface
* __basecamp-url__: your basecamp url
* __basecamp-token__: your basecamp token (log into basecamp, click 'my info' and the 'show your tokens'
* __basecamp-id__: your project basecamp id
* __hudson-url__: url to your husdon server API
* __hudson-jobs__: list of jobs to test
* __bug-todolist-name__: if you choose to track bugs through a special todo list, write it's name here. If you omit this parameter, baseboard will track the bug flagged items
* __display__: project display settings. Accepted values are : 'onlyOnActivity' (bugs or milestones pending), 'never', 'always'

## Team

```yaml
  _member1_basecamp_user_id_:
    name: member1_displayed_name
```

* __member1_basecamp_user_id__: basecamp user id
* __name__: name asociated to the id in baseboard interface (for readability purpose, you might like to keep it short)