####Is it possible to set up automated scanning behind secure login?  
  
No, scanning can't be automated behind secure login. For such processes you need to [extract cookies](content-behind-secure-login) with you browser's dev. tools and pass them on to the proxy. Some cookies get invalidated over time, and we don't store cookies either.  
  