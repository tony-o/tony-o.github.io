Raku One Liners
raku-one-liners
rakudo
A running collection of Raku one-liners, such as listing every file under a directory or testing whether elements appear in another array.

This page will get updated once in a while

### Array elements in another array

```raku
say [&&] ([||] $_ ∈ (1,2,3) for (1, 2));
```

### All files/folders in directory

```raku
my @files = -> IO() $a { my &s = &?BLOCK; |($_.d ?? |($_,s($_)) !! $_ for $a.dir) }('/tmp');
```

#### Just files

```raku
my @files = -> IO() $a { my &s = &?BLOCK; |($_.d ?? |s($_) !! $_ for $a.dir) }('/tmp');
```

