## DPUL Objects

### Exhibits

Created from Figgy collections and have Resources. They can have custom fields.

### Resources

A Resource is mostly a manifest url. Data is indexed from the manifest into solr. Look at a `Spotlight::Resource` to see a couple other fields. 

The manifest url is indexed in solr as `content_metadata_iiif_manifest_field_ssi`. Two Resources may have the same manifest url. That's because pomegranate saves the resource as a member of its exhibit. So if one figgy resource is in two exhibits, it will be two resources in dpul. Note this is our local implementation; default spotlight does not create multiple resources, but instead uses prefixed solr fields to distinguish between data relevant to different exhibits.

### SolrDocumentSidecar
A record in the DB that stores some extra data about the resource in the form of a hash of solr fields / values in an attribute called `data`. It appears to store data that it got from the manifest as well as custom fields.

## Resource IDs

1. Database id. These are sequential and are indexed in solr as `spotlight_resource_id_ssim`.
1. Solr document id. These are opaque, assigned by solr, and used as the document_id for saved bookmarks.
1. Access id aka noid. These are used for dpul urls and are based on arks. These are indexed as `access_identifier_ssim`

## Helpful snippets for poking around in a console

Scenario: Looking at the data objects for an item when what you have is its url

```
config = CatalogController.blacklight_config
repo = FriendlyIdRepository.new(config)
noid = "8049g8406"

# if you know there's just one you can do
# docs = repo.find(noid)["response"]["docs"]
# but if there might be more you need
docs = repo.search(q: "access_identifier_ssim:#{noid}")["response"]["docs"]

resources = docs.map{|doc| Spotlight::Resource.find(doc["spotlight_resource_id_ssim"].first.split("/").last)}

sidecars = resources.map{|r| Spotlight::SolrDocumentSidecar.where(resource_id: r.id)}
```

## Indexing collections in your development environment

Once you've indexed a collection it's a good idea to issue a commit to your solr repository since auto-commits have been removed from the configuration. You can do this in the rails console like:

`Blacklight.default_index.connection.commit`