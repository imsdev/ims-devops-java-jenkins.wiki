### Plugin Warnings in Manage Jenkins

![injectorwarning](https://github.com/imsdev/share2018/blob/master/media/mj1.png)

You may encounter a warning for the Environment Injector Plugin due to a security flaw where the environment variables that are saved are not secure. 

For more information, see Jenkins' documentation on the [Environment Injector Plugin](https://jenkins.io/security/advisory/2018-02-26/#SECURITY-248).

You can remove the Warning by going to **Configure** which of these warnings are shown.
Under **Hidden security warnings** click **Security warnings** then uncheck the box for the Environment Injector Plugin.

![injectorwarning](https://github.com/imsdev/share2018/blob/master/media/mj2.png)
