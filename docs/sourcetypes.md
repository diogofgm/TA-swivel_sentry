---
layout: default
title: Sourcetypes
nav_order: 6
---

# Sourcetypes

## sentry* (all matching sourcetypes)

| Fields | Source |
| ------ | ------ |
| `dvc` | Calculated: `coalesce(dvc_name,dvc_ip,dvc_host)` |
| `dest` | Calculated: `coalesce(dest_name,dest_ip,dest_host,dest)` |
| `src` | Calculated: `coalesce(src_name,src_ip,src_host,src)` |
| `app` | Calculated: `lower(app)` |
| `vendor` | Calculated: `"Swivel Secure"` |
| `product` | Calculated: `"AuthControl Sentry"` |
| `vendor_product` | Calculated: `"Swivel Secure AuthControl Sentry"` |

## sentry:rfc5424

Events are routed to a more specific sourcetype at index time:

| Sourcetype | Matches |
| ---------- | ------- |
| `sentry:radius` | `RADIUS` |

```conf
TIME_PREFIX = ^
TIME_FORMAT = %Y-%m-%dT%H:%M:%S.%3N%Z
MAX_TIMESTAMP_LOOKAHEAD = 32
SHOULD_LINEMERGE = true
LINE_BREAKER = ([\n\r]+)\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}
```

## sentry

Events are routed to a more specific sourcetype at index time:

| Sourcetype | Matches |
| ---------- | ------- |
| `sentry:radius` | `RADIUS` |

```conf
TIME_PREFIX = ^
TIME_FORMAT = %b %d %H:%M:%S
MAX_TIMESTAMP_LOOKAHEAD = 15
SHOULD_LINEMERGE = false
LINE_BREAKER = ([\n\r]+)\w{3} \d{2} \d{2}:\d{2}:\d{2}
```

| Fields | Source |
| ------ | ------ |
| `dvc_ip`, `app`, `pid`, `log_level` | Extraction `sentry_basefields` |
| `src_ip`, `nas_id`, `agent`, `user`, `event_message` | Extraction `sentry_event` |
| `vendor_action`, `user` | Extraction `sentry_login` |
| `vendor_action`, `user` | Extraction `sentry_session_start` |
| `user`, `session_update` | Extraction `sentry_session_update` |
| `user` | Extraction `sentry_invalid_credentials` |
| `user`, `vendor_action`, `error_message` | Extraction `sentry_user_provision` |
| `dest_user`, `vendor_action`, `sentry_email_list` | Extraction `sentry_user_created` |
| `email` | Extraction `sentry_user_notifications` |
| `user`, `email` | Extraction `sentry_message_sent` |
| `user`, `channel` | Extraction `sentry_processing_user` |
| `user` | Extraction `sentry_other` |
| `error_message` | Extraction `sentry_error` |
| `vendor_action` | Extraction `sentry_action` |
| `user` | Extraction `sentry_user` |
| `src_ip`, `src_port`, `user`, `vendor_action` | Extraction `sentry_request` |
| `user` | Extraction `sentry_cn_user` |
| `event_message` | Calculated: `coalesce(event_message,radius_event_message,scheduler_event_message)` |
| `action` | Lookup `sentry_actions` on `vendor_action` |
| `signature` | Lookup `sentry_signatures` on `vendor_signature` |

## sentry:scheduler

| Fields | Source |
| ------ | ------ |
| `dvc_ip`, `app`, `pid`, `log_level` | Extraction `sentry_basefields` |
| `scheduler_event_message` | Extraction `sentry_scheduler_event_message` |
| `vendor_action`, `repository` | Extraction `sentry_scheduler_user_sync` |
| `vendor_action`, `repository` | Extraction `sentry_scheduler_processing` |
| `user` | Extraction `sentry_scheduler_user` |
| `event_message` | Calculated: `coalesce(event_message,radius_event_message,scheduler_event_message)` |
| `action` | Lookup `sentry_actions` on `vendor_action` |
| `signature` | Lookup `sentry_signatures` on `vendor_signature` |

## sentry:activemq

| Fields | Source |
| ------ | ------ |
| `dvc_ip`, `app`, `pid`, `log_level` | Extraction `sentry_basefields` |
| `user`, `email` | Extraction `sentry_message_sent` |
| `action` | Lookup `sentry_actions` on `vendor_action` |
| `signature` | Lookup `sentry_signatures` on `vendor_signature` |

## sentry:session

| Fields | Source |
| ------ | ------ |
| `dvc_ip`, `app`, `pid`, `log_level` | Extraction `sentry_basefields` |
| `len`, `src_ip`, `src_port`, `radius_event_message` | Extraction `sentry_radius_event_message` |
| `user`, `vendor_action`, `vendor_signature` | Extraction `sentry_radius_access_request` |
| `src_ip`, `nas_id`, `agent`, `user`, `event_message` | Extraction `sentry_event` |
| `user` | Extraction `sentry_session_event_message` |
| `user` | Extraction `sentry_session_ldap_context` |
| `user` | Extraction `sentry_session_user_locked` |
| `user` | Extraction `sentry_radius_cn_user` |
| `event_message` | Calculated: `coalesce(event_message,radius_event_message,scheduler_event_message)` |
| `action` | Lookup `sentry_actions` on `vendor_action` |
| `signature` | Lookup `sentry_signatures` on `vendor_signature` |

## sentry:radius

| Fields | Source |
| ------ | ------ |
| `dvc_ip`, `app`, `pid`, `log_level` | Extraction `sentry_basefields` |
| `len`, `src_ip`, `src_port`, `radius_event_message` | Extraction `sentry_radius_event_message` |
| `user`, `vendor_action`, `vendor_signature` | Extraction `sentry_radius_access_request` |
| `user` | Extraction `sentry_radius_cn_user` |
| `action` | Lookup `sentry_actions` on `vendor_action` |
| `signature` | Lookup `sentry_signatures` on `vendor_signature` |

## Event types and tags

| Event type | Search | Tags |
| ---------- | ------ | ---- |
| `authentication_successfull` | `"Login successful for user"` | `authentication` |
| `authentication_unsuccessfull` | `"Login failed for user"` | `authentication` |
| `sentry_session_start` | `sourcetype="sentry*" "Session started"` | `network`, `session`, `start` |
| `sentry_change` | `sourcetype="sentry*" vendor_action=moved` | - |
| `sentry_change_configuration` | `sourcetype="sentry*" "Configuration changes applied"` | - |
| `sentry_create_pin` | `sourcetype="sentry*" "PIN created"` | `change`, `account` |
| `sentry_create_user` | `sourcetype="sentry*" "User * created"` | `change`, `account` |
| `sentry_account_lock` | `sourcetype="sentry*" "has been locked"` | `change`, `account` |
| `sentry_license_warning` | `sourcetype="sentry*" "The number of users in the Sentry users group has exceeded the license"` | - |
| `sentry_start` | `sourcetype="sentry*" "Session started for user"` | - |
| `sentry_end` | `sourcetype="sentry*" "Login successful for user"` | - |
| `sentry_audit` | `sourcetype="sentry*" Viewed the Sentry log.` | - |
| `sentry_radius` | `sourcetype="sentry*" RADIUS` | - |
