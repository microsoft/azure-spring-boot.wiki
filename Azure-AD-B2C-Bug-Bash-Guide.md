# Azure AD B2C Bug Bash

## Requirement

* maven 3.5.x and above
* jdk 8
* git

## Preparing environment

* For spring boot 2.1.x(Recommended).

```
git clone https://github.com/Microsoft/azure-spring-boot.git
cd azure-spring-boot
git checkout aad-b2c-integration-with-spring-security-5.1.3
mvn clean install
```

Then following this [guide](https://github.com/Microsoft/azure-spring-boot/blob/aad-b2c-integration-with-spring-security-5.1.3/azure-spring-boot-samples/azure-active-directory-b2c-oidc-spring-boot-sample/README.md)
to configuration sample code.

* For spring boot 2.0.x.

```
git clone https://github.com/Microsoft/azure-spring-boot.git
cd azure-spring-boot
git checkout aad-b2c-integration
mvn clean install
```

Then following this [guide](https://github.com/Microsoft/azure-spring-boot/blob/aad-b2c-integration/azure-spring-boot-samples/azure-active-directory-b2c-oidc-spring-boot-sample/README.md)
to configuration sample code.
