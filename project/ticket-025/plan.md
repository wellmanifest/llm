# Plan: ticket-025

Close all 4 non-closed `outputSchema` definitions in `operations/dockuri.json` (`llm_validate_request_document`, `llm_validate_response_document`, `llm_load_strict_json`, `llm_parse_rfc3339`) and add recursive `_assert_closed_schema` plus live return-shape parity tests in `operations/test_dockuri_manifest.py`.
