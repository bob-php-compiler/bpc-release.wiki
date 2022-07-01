BPC is highly compatible with PHP, you can check it by run phpt tests.

**highly** does not mean **100%**. So modify or split some phpt tests to pass or test the specific feature is unavoidable, but the modifications must be resonable and should be in a whiltelist.

BPC targets PHP 7.2.19, so we copy PHP's phpt tests from PHP 7.2.19 release.

@see [bpc-php-7.2.19-tests](https://github.com/bob-php-compiler/bpc-php-7.2.19-tests)

Before we implement all the extensions, you can only run the phpt tests by folder or by list or by single, but not run them in a whole.
