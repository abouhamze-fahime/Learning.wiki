# Getting Help :
    ### get-help scaffold-dbcontext –detailed

 ###  Scaffold-DbContext 
*      [-Connection] <String> 
*      [-Provider]   <String> 
*      [-OutputDir   <String>] 
*      [-ContextDir  <String>] 
*      [-Context     <String>] 
*      [-Schemas <String[]>] 
*      [-Tables  Tables <String[]>]
*      [-DataAnnotations] 
*      [-UseDatabaseNames] 
*      [-Force] 
*      [-NoOnConfiguring] 
*      [-Project <String>] 
*      [-StartupProject <String>] 
*      [-Namespace <String>] 
*      [-ContextNamespace <String>]
*      [-NoPluralize]
*      [-Args <String>] 
*      [<CommonParameters>]


## Example 
   Scaffold-DbContext "Server=.;Database=MyPizza1;Trusted_Connection=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models -ContextDir 
    AppDbContext -Context  AppContext -DataAnnotations -Force -Project WebApi -StartupProject WebApi -NoPluralize