There may be issues deleting objects from the repository using ActiveFedora due to JCR referential integrity constraint (that may be related to versions).

Try deleting the versions separately, starting with the oldest first.  List the versions:

    curl -u [user:pass] {resource_uri}/fcr:versions

You should see the `hasVersion` triples.  Delete a version:

    curl -u [user:pass] -X DELETE {resource_uri}/fcr:versions/{version_slug}

If you try to delete the most recent recent, you may get the error:

    Cannot remove most recent version snapshot.

After deleting all but the most recent version, try deleting the object:

    curl -u [user:pass] -X DELETE {resource_uri}