### What's this bot about?
This is a telegram bot writen in python for searching data on Google Drive. Supports multiple Shared Drives (TDs). Able to clone data from drive.

### Can I deploy this bot on [Railway](https://railway.app)?
No, they will flag your account.

### Why there's no "Deploy to Heroku" button?
Deploy with [Workflow](https://github.com/l3v11/SearchX/wiki/Deploying-to-Heroku#deploying-with-workflow) or [CLI](https://github.com/l3v11/SearchX/wiki/Deploying-to-Heroku#deploying-with-cli). But if you need that button, follow the below steps
- Fork the [repo](https://github.com/l3v11/SearchX)
- Upload this [app.json](https://gist.github.com/l3v11/abb7c0461629883aed5a8bda8142e805) file on the root directory of your forked repo
- Then add the below code in Readme.md
```
[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/<username>/SearchX)
```
> **Note**: Remember to replace `<username>` with your GitHub username

### Does this bot support recursive search?
Yes, that means it can search on sub-directories too.

### Will this bot work with Folder ID?
No

### Does this bot support cloning files?
Yes, that means it can clone data from drive or gdtot links.

### How to remove commit id from a gist raw link?
For example here's a gist raw link from which we will remove the commit id
```
https://gist.githubusercontent.com/l3v11/7o1eed3691f87f7dcah11af1ld4bdeb1/raw/92b7a460031d5v171a546ccad274f3e7f44fka46/config.env
```
Now focus on the link, there's an alphanumeric code exists after **raw** and before **config.env**. That's the commit id. Now remove that code along with a slash (**/**). So the final link will be like this
```
https://gist.githubusercontent.com/l3v11/7o1eed3691f87f7dcah11af1ld4bdeb1/raw/config.env
```

### How to add SAs into Shared Drive
- Mount the accounts folder
```
cd accounts
```
> Grab emails form all SAs into emails.txt file

- For Windows using PowerShell
```
$emails = Get-ChildItem .\**.json |Get-Content -Raw |ConvertFrom-Json |Select -ExpandProperty client_email >>emails.txt
```
- For Linux / MacOs
```
grep -oPh '"client_email": "\K[^"]+' *.json > emails.txt
```
- Unmount the acounts folder
```
cd ..
```
- Now add emails from emails.txt to a Google Group, then add that Google Group to your Shared Drive and promote to `Manager`. After that delete email.txt file from the accounts folder.

### How to get GDToT cookies
- Login / Register to [GDToT](https://new.gdtot.eu)
- Copy the below script and paste it on the address bar
```
javascript:(function () {
  const input = document.createElement('input');
  input.value = JSON.stringify({url : window.location.href, cookie : document.cookie});
  document.body.appendChild(input);
  input.focus();
  input.select();
  var result = document.execCommand('copy');
  document.body.removeChild(input);
  if(result)
    alert('Copied cookies to clipboard');
  else
    prompt('Copy the below cookies\n', input.value);
})();
```
- Hit enter and the browser will prompt an alert
- Now check the clipboard, there will be a data like this, that's the GDToT cookies
```
{"url":"https://new.gdtot.eu/","cookie":"crypt=NGxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxWdSVT0%3D; PHPSESSID=k2xxxxxxxxxxxxxxxxxxxxj63o"}
```
- Then focus on the cookies, there will be the value of `PHPSESSID` and `CRYPT`

### Getting this error - 'python3' is not recognized as an internal or external command, operable program or batch file.
Use `py` instead of `python3`

### How to fix when the bot gets stuck while searching?
Check the log file first. If it doesn't help then go [here](https://github.com/l3v11/SearchX/tree/master/bot/helper/drive_utils/gdriveTools.py#L30) and change the `telegraph_limit` value to a lower value. Default is 95.