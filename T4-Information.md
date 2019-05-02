http://www.gamasutra.com/blogs/ByronMayne/20160121/258356/Code_Generation_in_Unity.php

TestingTemplate.tt (Don't use this. Just generate a preprocessed template):
```
<#@ template debug="false" hostspecific="false" language="C#" #>
<#@ output extension=".cs" #>
<#
	_m_ClassNameField = "TestClass";
#>
<#@ include file="$(ProjectDir)RuntimeTextTemplate1.tt"#>
```

RuntimeTemplate.tt:
```
<#@ template language="C#" #>
<#@ assembly name="System.Core" #>
<#@ import namespace="System.Linq" #>
<#@ import namespace="System.Text" #>
<#@ import namespace="System.Collections.Generic" #>
<#@ parameter name="m_ClassName" type="System.String" #>
using UnityEditor;

public static class <#= m_ClassName #>
{

}
```