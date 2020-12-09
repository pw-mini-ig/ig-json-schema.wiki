== Schema variants ==
IG JSON schema has two similar variants that can be more or less appropriate depending on your use case.

This documentation uses mostly the permissive variant in examples, though usually a strict version is provided as well.

=== Strict ===
The '''strict''' variant explicitly states the positions of all text fragments (e.g. statements and their components). It is most suitable for exchanging data between tools. Users looking for a readable annotation format may find the strict variant too cluttered.

;Example component in strict mode
<source lang="yaml">
attribute:
  text: The State
  begin: 0
  length: 9
</source>

=== Permissive ===
The '''permissive''' variant lets you omit the <code>begin</code> and <code>length</code> properties, greatly simplifying the output. It also allows you to reduce some nodes from being complex objects to simply specifying a string (see examples below). The permissive variant of the schema can also validate the strict variant and the two can be freely mixed. This variant is most appropriate for user display. It should not be used as a format for exchanging data between tools, due to possible ambiguity and loss of data (see section ''Permissive variant ambiguity'').

;Example
Let's try to simplify the component previously written in the strict variant. By removing the <code>begin</code> and <code>length</code> properties, we get:
<source lang="yaml">
attribute:
  text: The State
</source>
This is a valid structure in the permissive variant, but we can do better by removing the text property as well:
<source lang="yaml">
attribute: The State
</source>

=== Permissive variant ambiguity ===
...