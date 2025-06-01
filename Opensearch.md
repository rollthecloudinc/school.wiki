# Notes

* Security completely disabled
* Single node cluster
* Does not have RAG yet enabled

# install
```bash
ansible-playbook playbooks/install_opensearch.yml
```

## start

```bash
/opt/opensearch-2.19.0/bin/opensearch
```

# create document

```bash
curl -X POST "http://127.0.0.1:9200/test-index/_doc/1" -H 'Content-Type: application/json' -d'
{
  "name": "Test Item",
  "description": "This is a test item",
  "created_at": "2025-06-01T17:20:00"
}'
```

# get document

```bash
curl -X GET "http://127.0.0.1:9200/test-index/_doc/1" -H 'Content-Type: application/json'
```