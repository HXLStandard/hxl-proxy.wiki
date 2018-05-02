The ``#valid_correlation`` test in [[HXL schemas]] allows you to test whether one value is always aligned with another one. The test is one way: it will test that the values of the columns matched by the [[tag patterns]] in _#valid_correlation_ always correspond to the same value in the column matched by the tag pattern in _#valid_tag_, but not the other way around. A couple of examples will help make it clear.

## 1:1 correspondences

Consider the following data

\#adm1+name | #adm1+code
-- | --
Coast | XX01
Cast | XX01
Coast | X01
Coast | XX01
Coast | XX01

You could use the following rule to test for correlation from the first column to the second:

```
{
    "#valid_tag":"#adm1+name",
    "#valid_correlation":"#adm1+code",
    "#description":"Admin1 name does not correspond with P-code"
}
```

With this rule, the HXL validation engine would detect the error "Cast" => "XX01" (and suggest the correction "Coast"), but would not detect the error "Coast" => "X01".

The following rule tries the correlation the other way:

```
{
    "#valid_tag":"#adm1+code",
    "#valid_correlation":"#adm1+name",
    "#description":"Admin1 P-code does not correspond with name"
}
```
With this rule, the HXL validation engine would detect the error "X01" => "Coast" (and suggest the correction "XX01"), but would not detect the error "XX01"=>"Cast". When you require a two-way correspondence, you need to add two rules:

```
[
    {
        "#valid_tag":"#adm1+name",
        "#valid_correlation":"#adm1+code",
        "#description":"Admin1 name does not correspond with P-code"
    },
    {
        "#valid_tag":"#adm1+code",
        "#valid_correlation":"#adm1+name",
        "#description":"Admin1 P-code does not correspond with name"
    }
]
```

