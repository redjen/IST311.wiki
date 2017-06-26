# Background and initialization

The AccountDao interface defines the behavior of a class that gets account data. Use it for all operations that require reading and writing accounts in storage. AccountDao implementations throw AccountDaoException if problems reading or writing the account data are encountered. This may or may not be fatal depending on circumstance. It's best to handle this exception when using the AccountDao instead of throwing it, if possible.

The first step is to initialize the DAO. The factory pattern is used here to reduce the amount of refactoring needed if the AccountDao implementation changes from one storage type to another.

    AccountDao dao = AccountDaoFactory.getDao();

The dao will return null if an account is not found. This should always be checked performing any operations involving the account.


# Authenticating accounts

Authenticating accounts is a two-step process. First, check that the account exists. Second, validate the password. Failing either of these fails authentication.

    Account account = dao.getAccountByLoginName("username");
    if (account != null && account.validatePassword("password")) {
        // do stuff
    }