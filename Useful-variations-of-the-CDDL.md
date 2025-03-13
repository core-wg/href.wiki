The CDDL does not express all constraints. Implementations that want to rely on the CDDL constraints may make use of this longer list:

* `; not expressed in this CDDL spec: trailing defaults to be left off` is already in the document
* text (and text-or-pet) inside host-name has the extra constraint that no dots can be in there (neither in the text nor in the pet version); could be expressed as in CDDL as *TBD*.
* The `null / []` choice in `query` is only a choice when `discard=0` and `path=null`. (Come to think of it, things might be simplified here a bit now that we do have defaults!)
* The text-or-pet (and lists thereof) can have more details if expressed with generics:

  ```cddl
  # bit TBD here
  text-or-pet<CAN_BE_IN_PET, NOTALLOWED> = text .abnf not<NOTALLOWED> /
      text-pet-sequence<CAN_BE_IN_PET, NOTALLOWED> .feature "extended-cri"
  text-pet-sequence<P, N> = [?text1<N>, ((+(pet1<P, N>, text1<N>), ?pet1<P, N>) // pet1<P, N>)]
  pet1<CAN_BE_IN_PET, NOTALLOWED> = bytes .ne '' .ne ...
  text1<NOTALLOWED> = text .ne "" .ne ...

  text-or-pet-path = text-or-pet<gen-delims .cat ..., "">
  text-or-pet-host-name = text-or-pet<..., ".">
  ```

The choices expressed in the CDDL with those constraints can also be expressed in a pivoted way, which will yet need proof (or even checking) for equivalence:

```cddl
; not expressed in this CDDL spec: trailing defaults to be left off

CRI-Reference = CRI
  / Ref-From-Auth
  / Ref-Nonzero-Discard
  / Ref-Discard-Start-Path
  / Ref-Discard-Start-Query
  / Ref-Discard-Start-Fragment

Ref-From-Auth = [null, authority / no-authority, path, query / null, fragment / null]
Ref-Nonzero-Discard = [DISCARD_ALL / 1..127, path, query / null, fragment / null]
Ref-Discard-Start-Path = [0, path .ne [], query / null, fragment / null]
Ref-Discard-Start-Query = [0, null, query / [], fragment / null]
Ref-Discard-Start-Fragment = [0, null, null, fragment / null]
```