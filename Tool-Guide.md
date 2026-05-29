# Tool Guide

This page maps common user goals to PKI Studio MCP tools.

## Certificate Inspection

Use:

- `parse_certificate`
- `parse_asn1`
- `summarize_asn1`
- `resolve_oid`

`parse_certificate` returns certificate-specific structure, details, and CDP/AIA/OCSP network plans without network access. Use `parse_asn1` or `summarize_asn1` when you also need the raw DER tree.

## DER / ASN.1 Structure Inspection

Use:

- `parse_asn1`
- `summarize_asn1`
- `describe_node`
- `extract_asn1_node`
- `asn1_node_value`
- `normalize_asn1_input`

Start with `summarize_asn1` for a compact overview. Use `parse_asn1` when you need node ids, then use `describe_node`, `extract_asn1_node`, or `asn1_node_value` for focused inspection.

## OID Utilities

Use:

- `encode_oid`
- `decode_oid_value`
- `resolve_oid`

Use `resolve_oid` to map dotted OIDs to known names bundled with PkiStudioJS.

## Key And Certificate Matching

Use:

- `certificate_matches_key`
- `recognize_key_material`
- `verify_key_pair`

Use `certificate_matches_key` when you have a certificate and either a private key or an SPKI public key. Use `verify_key_pair` when you have a PKCS#8 private key and an SPKI public key.

## Key Pair And CSR Generation

Use:

- `list_supported_key_algorithms`
- `generate_key_pair`
- `create_csr`
- `create_self_signed_certificate`

Use these tools for development and testing workflows. Choose an algorithm from `list_supported_key_algorithms` before generating a key pair.

## PKCS#12 / PFX

Use:

- `read_pkcs12`
- `write_pkcs12`
- `parse_certificate`
- `recognize_key_material`
- `certificate_matches_key`

Use `read_pkcs12` to inspect PFX contents. Use certificate and key tools afterwards to summarize extracted material or verify matches.

## ASN.1 Type Identification

Use:

- `sift_pki_asn1_definition_candidates`
- `sift_asn1_definition_candidates`
- `list_asn1_definition_sifter_features`

Use the PKI sifter first for common certificate, CSR, PKCS#8, and CMS structures. Use the generic sifter with custom ASN.1 definitions when you have your own schema corpus.

## ASN.1 Instance Creation

Use:

- `parse_asn1_definition`
- `validate_asn1_schema`
- `validate_asn1_instance`
- `create_asn1_instance`
- `list_asn1_builder_features`

Use these tools to parse supported ASN.1 definition subsets, validate JSON instances, and create DER output.

## Network Resource Fetching

Use:

- `fetch_certificate_network_resources`

This tool performs external HTTP(S) access for certificate CDP/AIA/OCSP-related resources. Use it only when network access is expected and permitted.