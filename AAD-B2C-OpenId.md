# Integrate AAD B2C OpenId Connect with Spring Security.

## Overview
Almost all spring web applications are sensitive to security, they may leverage spring security framework
to customizable authentication and access-control. Assume there is one web application with spring
security. One use sign-in process may take the process in steps:

* A user is prompted to log in with a username and password.
* The web application (successfully) verifies that the password is correct for the username.
* The context information for that user is obtained.
* A security context is established for the user.
* The user proceeds, potentially to perform some operation which is potentially protected by an access
control mechanism which checks the required permissions for the operation against the current security
context information.
* The web application need to implement the `UserDetailService` to produce and manage `User` and store
it to `SecurityContextHolder`.

But for now you may have a better choice for web application security, leverage AAD B2C as outsourcer
and delegate the authentication to AAD B2C.

## Sign In/Up/Out Scenario

### Spring Security Configuration.

Typically session `WebSecurityConfigurerAdapter` configuration may looks like below code. Assume that
you have one web application deployed in Azure. It may be one simple web site like `Photo gallery`.
The web site may allow users to upload photos, as well as something like `CRUD`. Like most web site, 
there is one home page for everyone from internet, as well as one button named `Sign up or in`. We stop
the story here and talk more details about `Sign up or in` Scenario.

AAD B2C provides the `Policy` for such kind of `Sign up or in` scenario of web site. And take care of
the processes like `Sign up` or `Sign in` transparently to web site. The only thing you need to do about
`Sign in` is just redirecting the users to AAD B2C endpoint when users click that button. Different to
spring security normal ways, there is no need to configure login like `formLogin` or `HttpBasic`.

Fortunately our package make things easier when redirecting users to AAD B2C `Sign in` endpoint, as well
as the scenario that accessing resource from web site without login. We provide one **Required** bean of 
`authenticationEntryPoint` for security configuration. According to the concept of spring security, it
acts when exceptions occur, and redirect to AAD B2C endpoint for `Sign in` process. After `Sign in`
success, the AAD B2C will redirect the users back to one `Reply URL`. Then the process of `Sign in` from
your web site complete. From web site side, only need to provide the AAD B2C policy name and `Reply URL`
from `application.yml`.

The `Sign up` almost the same process as `Sign In`, we can skip this here.

`logoutSuccessHandler` and `filter` when configuring `HttpSecurity`.

```java
@Slf4j
@EnableWebSecurity
public class WebSecurityConfiguration extends WebSecurityConfigurerAdapter {

    private AADB2CEntryPoint aadb2CEntryPoint;

    private AADB2CLogoutSuccessHandler aadb2CLogoutSuccessHandler;

    private AADB2CFilter filter;

    public WebSecurityConfiguration(AADB2CEntryPoint entryPoint, AADB2CLogoutSuccessHandler successHandler,
                                    AADB2CFilter filter) {
        this.aadb2CEntryPoint = entryPoint;
        this.aadb2CLogoutSuccessHandler = successHandler;
        this.filter = filter;
    }

    @Override
    public void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests()
                .antMatchers("/", "/favicon.ico")
                .permitAll()
                .anyRequest()
                .authenticated()
                .and()
                .exceptionHandling()
                .authenticationEntryPoint(aadb2CEntryPoint)
                .and()
                .logout()
                .logoutRequestMatcher(new AntPathRequestMatcher("/logout"))
                .logoutSuccessHandler(aadb2CLogoutSuccessHandler).deleteCookies("JSESSIONID")
                .and()
                .csrf()
                .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
                .and()
                .addFilterBefore(filter, UsernamePasswordAuthenticationFilter.class);
    }
}
```

### Direct workflow of customer application leverage AAD B2C.

![AAD B2C openId native work flow](https://github.com/Incarnation-p-lee/spring-security-example/blob/master/b2c-sign-in-or-up-workflow.png)

* First the user try to access protected resource from customer application.
* Then the customer application will redirect to AAD B2C login page.
* After login success, AAD B2C will redirect to reply URL (registry in AAD application) with id_token
and code.
* Customer application get the id_token and(or) code and mark the user authenticated.


### Integration with Spring Security.

The integration try to make the thing and workflow more easy and friendly to customer application security implementation. With several required or optional bean provide by azure-spring-boot.

* `AADB2CEntryPoint` implements `AuthenticationEntryPoint`
* `AADB2CFilter` extends `OncePerRequestFilter`
* `AADB2CLogoutSuccessHandler` implements `LogoutSuccessHandler`

As AAD B2C will take care of the sign in/up/out transparent to customer application, we could better to leverage spring security login process, like `FormLogin()` or something like that. Typically we should leverage B2C with spring security like this:

```java
http.exceptionHanding().authenticationEntryPoint(new AADB2CEntryPoint());
``` 

Secondly, we would like to add one **Filter** to take care the id_token and(or) code redirect from AAD B2C with reply URL. In this filter, we may do some work like id_token parsing, validation, generate authentication token ... and finally update the SecurityContextHolder. The customer application security configuration may leverage this filter like this:

```java
http.addFilterBefore(new AADB2CFilter(), UsernamePasswordAuthenticationFilter.class);
```

Finally, when user try to sign out from the customer application, the spring security `LogoutFilter` takes care of this work elegantly. But unfortunately, the AAD B2C side doesn't know this and it consider the id_token is still alive. So we also provide one `AADB2CLogoutSuccessHandler` (optional) to tell the AAD B2C the id_token expired. 

```java
http.logoutSuccessHandler(new AADB2CLogoutSuccessHandler());
```
### Spring security workflow of customer application leverage AAD B2C.

![AAD-B2C-openId-spring-security](https://github.com/Incarnation-p-lee/spring-security-example/blob/master/b2c-sign-in-or-up-openid-workflow-with-sprint-security.png)

### Leverage above 3 beans in you web application.

With some minor configuration from `application.yml`, we can leverage these 3 beans and configuration our web application security easily. The AAD B2C configuration may looks like below:
```yaml
server:
  port: 8080
azure:
  activedirectory:
    b2c:
      tenant: ${your-tenant-id}
      client-id: ${your-client-id}
      policies:
        sign-up-or-sign-in: # Required
          name: ${your-policy-name}
          redirect-uri: http://localhost:8080/ # Only absolute URL is supported        
        password-reset: # Optional
          name: ${your-policy-name}
          redirect-uri: http://localhost:8080/ # Only absolute URL is supported
        profile-edit: # Optional
          name: ${your-policy-name}
          redirect-uri: http://localhost:8080/ # Only absolute URL is supported
      # Required
      logout-success-url: http://localhost:8080/ # Only absolute URL is supported
      # Optional
      password-reset-url: http://localhost:8080/password-reset # Only absolute URL is supported
      # Optional
      profile-edit-url: http://localhost:8080/profile-edit # Only absolute URL is supported
```

Within this configuration, the AAD B2C starter will create these 3 beans in above from spring context, and then you can inject them to your web security configuration.


### To be continue...