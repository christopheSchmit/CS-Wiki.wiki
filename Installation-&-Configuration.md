choco install postgresql13

bbc42052b7014cd8931f11e190d929e4

choco install flyway.commandline

c:\ProgramData\chocolatey\lib\flyway.commandline\tools\flyway-7.8.1\flyway -locations=filesystem:c:\Users\chris\source\repos\JCSP\Sql\ -url=jdbc:sqlserver://localhost;database=db_jcsp -user=sa -password=custo clean

c:\ProgramData\chocolatey\lib\flyway.commandline\tools\flyway-7.8.1\flyway -locations=filesystem:c:\Users\chris\source\repos\JCSP\Sql\ -url=jdbc:sqlserver://localhost;database=db_jcsp -user=sa -password=custo migrate

c:\ProgramData\chocolatey\lib\flyway.commandline\tools\flyway-7.8.1\flyway -locations=filesystem:c:\Users\chris\source\repos\JCSP\Sql\ -url=jdbc:sqlserver://localhost;database=db_jcsp -user=sa -password=custo info


