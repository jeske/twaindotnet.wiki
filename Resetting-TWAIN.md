I would like a way to "hard reset" TWAIN, when it's stuck on an existing operation.. without waiting for the long ~5 minute twain timeout. I have not figured out how to do this yet. These are some ideas I'm collecting to try.

#### See Handling Status Returns, page 3-28

Start by checking and printing the detailed status return code after errors

#### Handling Sequence Error, page 3-26 

```
if (TWCC_SEQERROR)
 // Assume State 7, start backing out from State 7 until
 // the Condition Code != TWCC_SEQERROR
 State 7 to 6 DG_CONTROL / DAT_PENDINGXFERS / MSG_ENDXFER
 State 6 to 5 DG_CONTROL / DAT_PENDINGXFERS / MSG_RESET
 State 5 to 4 DG_CONTROL / DAT_USERINTERFACE / MSG_DISABLEDS
 State 4 to 3 DG_CONTROL / DAT_IDENTITY / MSG_CLOSEDS
```

#### Unexpected display of UI, page 3-28

> It is important to note that if an application requests the User Interface be suppressed, and the data source returns a code of TWRC_CHECKSTATUS, this means only that User Interface suppression was not possible. The transition to State 5 still occurred.

#### Check Pending Xfers, page 8-54

```
DG_CONTROL / DAT_PENDINGXFERS / MSG_ENDXFER
DG_CONTROL / DAT_PENDINGXFERS / MSG_GET
DG_CONTROL / DAT_PENDINGXFERS / MSG_RESET
```


