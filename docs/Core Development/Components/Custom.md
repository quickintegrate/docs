---
sidebar_position: 1
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Custom

**Custom** Node is a component node, present in all project type studios. It is a more advanced node configuration as it involves actual coding in Java. A custom node is used in complex flows to combine multiple steps into one. Users can drag drop and edit the code, writing their own logic to achieve the desired output.

Following are the steps on how to use custom-node:

**Step 1**: Create a new service in your project or use an existing service. Refer TRREST_CUSTOM project for this example.

<img src={useBaseUrl('/img/Core Development/Components/custom2.png')} />

**Step 2**: We drag the custom component and name it sort, from the left side panel.

<img src={useBaseUrl('/img/Core Development/Components/custom1.png')} />

This service is a simple rest trigger, where the customer input comes as a json body from the rest post request. We then perform transformation on the json body to java `List<Map<String, Object>>`. We can now use this list to sort the customers in the custom node.

**Step 3**: Right-Click on the custom node and you will see a java class template.

```java
import java.util.*;
import java.io.*;
import java.net.*;
import java.math.*;
import java.sql.*;
import java.nio.*;
import java.text.*;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import com.flow.common.exception.INTException;
import com.flow.core.processor.INTGenericProcessor;

@Component
public class sortByPrice_sort implements INTGenericProcessor {

    private static final Logger LOGGER = LoggerFactory.getLogger(sortByPrice_sort.class);

    @Override
    public boolean doProcess(Map<String, Object> pipeline, Map<String, Object> step) throws INTException {
        LOGGER.info("inside doProcess()");
        // TODO - Please add your logic here

        // Use this to put variable in pipeline
        /* pipeline.put("##OUTPUT##",""); */
        return false; // Suggests no error. True suggests error
    }
}
```
 Here the class name is sortByPrice(service name) +”_”+ sort(node name). You can write you logic in the doProcess().

**Note**: Don't change the class or method name. You can add imports or write new private methods.

**Step 4**: Now we will write our logic here.

```java
import java.util.*;
import java.io.*;
import java.net.*;
import java.math.*;
import java.sql.*;
import java.nio.*;
import java.text.*;


import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;


import com.flow.common.exception.INTException;
import com.flow.core.processor.INTGenericProcessor;


@Component
public class sortByPrice_sort implements INTGenericProcessor {


    private static final Logger LOGGER = LoggerFactory.getLogger(sortByPrice_sort.class);


    @Override
    public boolean doProcess(Map<String, Object> pipeline, Map<String, Object> step) throws INTException {
        List<Map<String, Object>> customers = (List<Map<String, Object>>) pipeline.get("customers");
        LOGGER.info("{} customer(s) data provided.", customers.size());


        customers.sort(Comparator.comparingDouble(
            m -> (double) m.get("price")
        ));
       
        LOGGER.info("sorted {} customer(s) by price.", customers.size());
        pipeline.put("sortedCustomers",customers);
        return false;
    }
}
```

We have sorted the customers by their price in ascending order and put the final list in the pipeline for the key “sortedCustomers”.

**Note**: The return boolean for the processor method doProcess is defined: Did error occured while processor execution? False determines no error, while true or throwing error means error occurred.

**Step 5**: By clicking on the save button the compiler will compile the code for any error. It will take some time to compile the class. If any error occurred it will be shown below.

<img src={useBaseUrl('/img/Core Development/Components/custom3.png')} />

For successful compilation, it will close the panel automatically.

Now just build the project as defined in the build. And deploy and start the application.

---

## Using pipeline values in later nodes

The pipeline is the shared data space of a service. Every node can read from it, and the custom node can also write to it.

**Reading a value** inside the custom node:

```java
Map<String, Object> actor = (Map<String, Object>) pipeline.get("get_actorO");
```

**Writing a value** inside the custom node:

```java
pipeline.put("val_decideO", output);
```

**Using a value in a later node** with the `$` prefix:

| Reference | Meaning |
|---|---|
| `$outO` | The whole value stored under the key `outO` |
| `$val_decideO.audit_id` | The field `audit_id` inside the Map stored under `val_decideO` |

How you use the reference depends on what the next node expects. It can be placed inside a SQL query, passed as an input to an agent, or used in a response. The custom node only puts the value in the pipeline. The next node decides how to use it.

:::tip
Put only what the next node needs in the pipeline. If a node needs a ready-made SQL statement, a JSON string or a final result, build it once in the custom node and reference it with `$`.
:::

---

## Example 1: Validate a decision and prepare the database update

:::info Example details
- **Project:** `prior_authorization_api`
- **Service:** `decide_reviewer_authorization`
- **Studio:** Integration
- **Custom node:** `val_decide`
:::

<video controls width="100%">
  <source src={useBaseUrl('/video/custom-node-reviewer-example.mp4')} type="video/mp4" />
</video>

### Why a custom node

This service has to validate the reviewer, the authorization status and every submitted decision, then prepare the SQL update and the audit JSON. Instead of spreading this across many separate nodes, the custom node combines all of these steps into one. It gives one clear output (`val_decideO`) that the next nodes can use directly.

### Where it sits in the flow

The custom node `val_decide` runs after the nodes that fetch the actor, the authorization and the existing procedures, and before the database nodes that save the result.

<img src={useBaseUrl('/img/Core Development/Components/custom-example1-flow.png')} />

### What it reads from the pipeline

```java
Map<String, Object> actor = (Map<String, Object>) pipeline.get("get_actorO");
Map<String, Object> auth = (Map<String, Object>) pipeline.get("get_authO");
List<Map<String, Object>> existingProcedures = (List<Map<String, Object>>) pipeline.get("get_procsO");
Map<String, Object> request = (Map<String, Object>) pipeline.get("transformReqO");
```

### What it puts in the pipeline

A single Map under the key `val_decideO`:

```java
Map<String, Object> output = new HashMap<>();
output.put("audit_id", UUID.randomUUID().toString());
output.put("reviewer_id", reviewerId);
output.put("request_id", auth.get("id"));
output.put("previous_status", status);
output.put("new_status", "DECIDED");
output.put("decisions", validatedDecisions);
output.put("decisions_json", decisionsJson);
output.put("procedure_update_sql", procedureUpdateSql);

pipeline.put("val_decideO", output);
```

### How the next nodes use it

| Pipeline value | Used in | How it is written |
|---|---|---|
| `procedure_update_sql` | DB node (update procedures) | `$val_decideO.procedure_update_sql` |
| `audit_id` | DB node (audit insert) | `'$val_decideO.audit_id'` |
| `decisions_json` | DB node (audit insert, as JSON) | `CAST('$val_decideO.decisions_json' AS JSON)` |
| `decisions` | Any later node that needs the list | `$val_decideO.decisions` |

The DB node for the audit record uses several values from the same output, plus values from earlier nodes:

```sql
INSERT INTO audit_events (id, request_id, actor_id, actor_role, action, previous_state, new_state)
VALUES (
  '$val_decideO.audit_id',
  '$get_authO.id',
  '$get_actorO.id',
  'REVIEWER',
  'AUTHORIZATION_DECIDED',
  JSON_OBJECT('status', 'IN_REVIEW'),
  JSON_OBJECT('status', 'DECIDED', 'procedures', CAST('$val_decideO.decisions_json' AS JSON))
);
```

:::note
Throwing `INTException("CODE", status)` stops the service and returns that error code and status to the caller. Returning `false` lets the flow continue to the next node.
:::

:::caution
This example builds SQL text in code. Values are escaped with the helper methods `sqlLiteral` and `jsonEscape` shown in the code. Always escape any value that comes from a request before putting it into SQL.
:::

<details>
<summary>View the full code</summary>

```java
import java.util.*;
import java.io.*;
import java.net.*;
import java.math.*;
import java.sql.*;
import java.nio.*;
import java.text.*;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import com.flow.common.exception.INTException;
import com.flow.core.processor.INTGenericProcessor;

@Component
public class decide_reviewer_authorization_val_decide
        implements INTGenericProcessor {

    private static final Logger LOGGER =
        LoggerFactory.getLogger(
            decide_reviewer_authorization_val_decide.class
        );

    @Override
    public boolean doProcess(
        Map<String, Object> pipeline,
        Map<String, Object> step
    ) throws INTException {

        Map<String, Object> actor =
            (Map<String, Object>) pipeline.get("get_actorO");

        Map<String, Object> auth =
            (Map<String, Object>) pipeline.get("get_authO");

        List<Map<String, Object>> existingProcedures =
            (List<Map<String, Object>>) pipeline.get("get_procsO");

        Map<String, Object> request =
            (Map<String, Object>) pipeline.get("transformReqO");

        if (actor == null || auth == null ||
            existingProcedures == null || request == null) {

            throw new INTException("INTERNAL_VALIDATION_ERROR", 500);
        }

        // 1. Verify reviewer role
        if (!"REVIEWER".equals(String.valueOf(actor.get("role")))) {
            throw new INTException("REVIEWER_ACCESS_DENIED", 403);
        }

        // 2. Verify reviewer assignment
        Object assignedReviewer = auth.get("assigned_reviewer_id");
        String reviewerId = String.valueOf(actor.get("id"));

        if (assignedReviewer == null ||
            !reviewerId.equals(assignedReviewer.toString())) {

            throw new INTException(
                "AUTHORIZATION_NOT_ASSIGNED_TO_REVIEWER", 403
            );
        }

        // 3. Verify authorization status
        String status = String.valueOf(auth.get("status"));

        if (!"IN_REVIEW".equals(status)) {
            throw new INTException("AUTHORIZATION_NOT_IN_REVIEW", 409);
        }

        // 4. Verify existing procedures
        if (existingProcedures.isEmpty()) {
            throw new INTException("NO_PROCEDURES_FOUND", 422);
        }

        // 5. Read submitted decisions
        List<Map<String, Object>> submitted =
            (List<Map<String, Object>>) request.get("procedures");

        if (submitted == null || submitted.isEmpty()) {
            throw new INTException("NO_DECISIONS_SUBMITTED", 422);
        }

        // 6. Build map of existing procedure IDs
        Map<String, Map<String, Object>> existingMap = new HashMap<>();

        for (Map<String, Object> procedure : existingProcedures) {

            String procedureId = String.valueOf(procedure.get("id"));
            existingMap.put(procedureId, procedure);

            if (!"PENDING".equals(String.valueOf(procedure.get("decision")))) {
                throw new INTException("PROCEDURE_ALREADY_DECIDED", 409);
            }
        }

        // 7. Validate submitted decisions
        Set<String> submittedIds = new HashSet<>();
        List<Map<String, Object>> validatedDecisions = new ArrayList<>();

        for (Map<String, Object> item : submitted) {

            if (item == null) {
                throw new INTException("INVALID_PROCEDURE_DECISION", 422);
            }

            Object procedureIdObject = item.get("procedure_id");
            Object decisionObject = item.get("decision");

            if (procedureIdObject == null || decisionObject == null) {
                throw new INTException("INVALID_PROCEDURE_DECISION", 422);
            }

            String procedureId = procedureIdObject.toString();
            String decision = decisionObject.toString();
            Object reasonObject = item.get("denial_reason");

            // Reject duplicate IDs
            if (!submittedIds.add(procedureId)) {
                throw new INTException("DUPLICATE_PROCEDURE_ID", 422);
            }

            // Reject procedure IDs not belonging to this request
            if (!existingMap.containsKey(procedureId)) {
                throw new INTException("INVALID_PROCEDURE_ID", 422);
            }

            // Validate decision
            if (!"APPROVED".equals(decision) && !"DENIED".equals(decision)) {
                throw new INTException("INVALID_PROCEDURE_DECISION", 422);
            }

            String denialReason = null;

            if (reasonObject != null) {
                String value = reasonObject.toString().trim();
                if (!value.isEmpty()) {
                    denialReason = value;
                }
            }

            // Denied procedure requires a reason
            if ("DENIED".equals(decision) && denialReason == null) {
                throw new INTException("DENIAL_REASON_REQUIRED", 422);
            }

            // Approved procedure must not have a denial reason
            if ("APPROVED".equals(decision) && denialReason != null) {
                throw new INTException("DENIAL_REASON_NOT_ALLOWED", 422);
            }

            Map<String, Object> result = new HashMap<>();
            result.put("procedure_id", procedureId);
            result.put("decision", decision);
            result.put("denial_reason", denialReason);

            validatedDecisions.add(result);
        }

        // 8. Ensure every existing procedure has a decision
        if (submittedIds.size() != existingMap.size()) {
            throw new INTException("INCOMPLETE_PROCEDURE_DECISIONS", 422);
        }

        // 9. Serialize validated decisions into JSON
        StringBuilder json = new StringBuilder();
        json.append("[");

        for (int i = 0; i < validatedDecisions.size(); i++) {

            Map<String, Object> item = validatedDecisions.get(i);

            if (i > 0) {
                json.append(",");
            }

            json.append("{");

            json.append("\"procedure_id\":\"")
                .append(jsonEscape(String.valueOf(item.get("procedure_id"))))
                .append("\",");

            json.append("\"decision\":\"")
                .append(jsonEscape(String.valueOf(item.get("decision"))))
                .append("\",");

            Object reason = item.get("denial_reason");

            // Use empty string instead of JSON null
            String reasonValue = reason == null ? "" : reason.toString();

            json.append("\"denial_reason\":\"")
                .append(jsonEscape(reasonValue))
                .append("\"");

            json.append("}");
        }

        json.append("]");

        String decisionsJson = json.toString();

        // 10. Build SQL with explicit matching collations
        String procedureUpdateSql =
            "UPDATE prior_auth_procedures p " +
            "JOIN JSON_TABLE(" +
                sqlLiteral(decisionsJson) + ", " +
                "'$[*]' COLUMNS (" +
                    "procedure_id VARCHAR(36) " +
                        "CHARACTER SET utf8mb4 " +
                        "COLLATE utf8mb4_unicode_ci " +
                        "PATH '$.procedure_id', " +
                    "decision VARCHAR(20) " +
                        "CHARACTER SET utf8mb4 " +
                        "COLLATE utf8mb4_unicode_ci " +
                        "PATH '$.decision', " +
                    "denial_reason TEXT " +
                        "CHARACTER SET utf8mb4 " +
                        "COLLATE utf8mb4_unicode_ci " +
                        "PATH '$.denial_reason' " +
                        "NULL ON EMPTY NULL ON ERROR" +
                ")" +
            ") AS d " +
            "ON p.id COLLATE utf8mb4_unicode_ci = " +
               "d.procedure_id COLLATE utf8mb4_unicode_ci " +
            "SET " +
                "p.decision = d.decision, " +
                "p.denial_reason = d.denial_reason " +
            "WHERE " +
                "p.request_id = " + sqlLiteral(auth.get("id")) +
                " AND p.decision = 'PENDING';";

        // 11. Prepare output for database transaction
        Map<String, Object> output = new HashMap<>();

        output.put("audit_id", UUID.randomUUID().toString());
        output.put("reviewer_id", reviewerId);
        output.put("request_id", auth.get("id"));
        output.put("previous_status", status);
        output.put("new_status", "DECIDED");
        output.put("decisions", validatedDecisions);
        output.put("decisions_json", decisionsJson);
        output.put("procedure_update_sql", procedureUpdateSql);

        pipeline.put("val_decideO", output);

        LOGGER.info(
            "Authorization decision validation completed for request: {}",
            auth.get("id")
        );

        return false;
    }

    // Escape special characters for valid JSON
    private static String jsonEscape(String value) {

        StringBuilder escaped = new StringBuilder();

        for (int i = 0; i < value.length(); i++) {

            char c = value.charAt(i);

            switch (c) {
                case '"':
                    escaped.append("\\\"");
                    break;
                case '\\':
                    escaped.append("\\\\");
                    break;
                case '\b':
                    escaped.append("\\b");
                    break;
                case '\f':
                    escaped.append("\\f");
                    break;
                case '\n':
                    escaped.append("\\n");
                    break;
                case '\r':
                    escaped.append("\\r");
                    break;
                case '\t':
                    escaped.append("\\t");
                    break;
                default:
                    if (c < 0x20) {
                        escaped.append(String.format("\\u%04x", (int) c));
                    } else {
                        escaped.append(c);
                    }
            }
        }

        return escaped.toString();
    }

    // Escape a value when embedding it in a SQL string literal
    private static String sqlLiteral(Object value) {

        if (value == null) {
            return "NULL";
        }

        String text = value.toString()
            .replace("\\", "\\\\")
            .replace("'", "''");

        return "'" + text + "'";
    }
}
```

</details>

---

## Example 2: Combine several node outputs into one result for an agent

:::info Example details
- **Project:** `Ai_Ops`
- **Service:** `analyzeAlert`
- **Studio:** Agentic
- **Custom node:** `analyzeAlert_custom`
:::

### Why a custom node

In this flow, five database nodes each return a part of the picture. The custom node combines them into one step. It reads all the outputs, applies the checks in order, and returns a single ready-made JSON result (`outO`). The agent can then use it as it is.

### Where it sits in the flow

The custom node `analyzeAlert_custom` runs after the validation node and the database nodes, and before the agent that returns the answer.

<img src={useBaseUrl('/img/Core Development/Components/custom-example2-flow.png')} />

### What it reads from the pipeline

Values in the pipeline can be a Map or a List, depending on what the earlier node returned.

| Pipeline key | Type | Comes from |
|---|---|---|
| `PayloadO` | Map | Validated input (`alert_id`) |
| `ctxO` | Map | DB node: alert, CI and catalog data |
| `repO` | Map | DB node: duplicate, incident and flap data |
| `topoO` | Map | DB node: parent and child alerts, maintenance window |
| `chkO` | Map | DB node: policy, baseline, certificate and settings |
| `routeO` | List | DB node: routing rules (one row per priority) |

```java
Map<String, Object> in = asMap(pipeline.get("PayloadO"));
Map<String, Object> ctx = asMap(pipeline.get("ctxO"));
Map<String, Object> rep = asMap(pipeline.get("repO"));
Map<String, Object> topo = asMap(pipeline.get("topoO"));
Map<String, Object> chk = asMap(pipeline.get("chkO"));
List<Map<String, Object>> routes = asList(pipeline.get("routeO"));
```

The helper methods `asMap` and `asList` accept either a Map or a List result, so the code works whichever way the DB node returns a single row.

### What it puts in the pipeline

One JSON string under the key `outO`:

```java
pipeline.put("outO", toJson(out));
```

The string always has the same keys, whether the result is a success or an error. Errors are returned inside the JSON, so the agent always receives something it can pass on.

### How the next node uses it

| Pipeline value | Used in | How it is written |
|---|---|---|
| `outO` | Agent / final response | `$outO` |

The next node takes the whole value as it is: `$outO`.

<details>
<summary>View the full code</summary>

```java
import java.util.*;
import java.io.*;
import java.net.*;
import java.math.*;
import java.sql.*;
import java.nio.*;
import java.text.*;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import com.flow.common.exception.INTException;
import com.flow.core.processor.INTGenericProcessor;

/**
 * Tool: analyzeAlert  (Agent 1 - Alert Intelligence)
 *
 * Reads the outputs of the five DB nodes and applies the rule order:
 *   P1 protection -> active incident -> duplicate -> topology -> maintenance -> policy -> flap -> baseline -> auto-fix -> fire
 *
 * Input keys (pipeline):
 *   PayloadO : Map  {alert_id}
 *   ctxO     : Map  (node ctx)    alert + CI + catalog + remediation facts
 *   repO     : Map  (node rep)    duplicate, active incident, flap facts
 *   topoO    : Map  (node topo)   parent/child alerts, child summary, maintenance window
 *   chkO     : Map  (node chk)    policy, baseline, cert, job, settings
 *   routeO   : List (node route)  alert_routing_rules rows
 * Output key:
 *   outO     : JSON string. It is exactly the final report shape (same 12 keys every time),
 *              so the agent can copy it without changing anything.
 *
 * Runs after analyzeAlert_validate, so alert_id is already checked and cleaned.
 * Never returns true. Every failure becomes a JSON error message.
 */
@Component
public class analyzeAlert_custom implements INTGenericProcessor {

    private static final Logger LOGGER = LoggerFactory.getLogger(analyzeAlert_custom.class);

    @Override
    public boolean doProcess(Map<String, Object> pipeline, Map<String, Object> step) throws INTException {
        LOGGER.info("inside doProcess()");
        String alertId = "";
        try {
            Map<String, Object> in = asMap(pipeline.get("PayloadO"));
            alertId = str(in, "alert_id");
            if (alertId == null) {
                alertId = ""; // already rejected by analyzeAlert_validate, kept only so the code below never meets null
            }

            Map<String, Object> ctx = asMap(pipeline.get("ctxO"));
            if (ctx == null || str(ctx, "alert_id") == null) {
                pipeline.put("outO", errorJson(alertId, "NOT_FOUND", "Alert " + alertId + " was not found in the alert store. Check the alert ID."));
                return false;
            }
            Map<String, Object> rep = asMap(pipeline.get("repO"));
            Map<String, Object> topo = asMap(pipeline.get("topoO"));
            Map<String, Object> chk = asMap(pipeline.get("chkO"));
            List<Map<String, Object>> routes = asList(pipeline.get("routeO"));
            if (rep == null || topo == null || chk == null) {
                pipeline.put("outO", errorJson(alertId, "INCOMPLETE_DATA", "Alert " + alertId + " was found but one of the supporting checks returned no data."));
                return false;
            }

            // ---------- alert facts ----------
            String type = str(ctx, "alert_type");
            String state = str(ctx, "state");
            String ciId = str(ctx, "ci_id");
            String ciName = str(ctx, "ci_name");
            boolean cmdbFound = ciName != null;
            String ciCrit = str(ctx, "ci_criticality");
            String severityRaw = str(ctx, "severity_raw");
            Double value = num(ctx, "metric_value");

            Map<String, Object> alert = new LinkedHashMap<String, Object>();
            alert.put("alert_type", type);
            alert.put("ci_id", ciId);
            alert.put("ci_name", ciName);
            alert.put("environment", str(ctx, "environment"));
            alert.put("event_time", str(ctx, "event_time"));
            alert.put("resource", str(ctx, "resource_name"));
            alert.put("metric", str(ctx, "metric_name"));
            alert.put("value", value);
            alert.put("threshold", num(ctx, "threshold_value"));
            alert.put("unit", str(ctx, "unit"));
            alert.put("severity_raw", severityRaw);

            if (state != null && !"ALERT".equalsIgnoreCase(state)) {
                Map<String, Object> o = new LinkedHashMap<String, Object>();
                o.put("status", "OK");
                o.put("alert_id", alertId);
                o.put("action", "NO_ACTION");
                o.put("priority", null);
                o.put("suppression_reason", null);
                o.put("master_alert_id", null);
                o.put("alert", alert);
                o.put("routing", null);
                o.put("remediation", null);
                o.put("grouped", null);
                o.put("evidence", null);
                o.put("summary", "Recovery event for " + (cmdbFound ? ciName : ciId) + " (state " + state + "). No alert action is required.");
                pipeline.put("outO", toJson(o));
                return false;
            }

            // ---------- priority ----------
            String prio = str(ctx, "default_priority");
            boolean typeKnown = prio != null;
            if (prio == null) {
                prio = "P3";
            }
            if (flag(ctx, "escalate_on_p1_ci") && "P1".equals(ciCrit)) {
                prio = "P1";
            }
            Double p1v = num(ctx, "p1_value_threshold");
            if (p1v != null && value != null && value.doubleValue() > p1v.doubleValue()) {
                prio = "P1";
            }

            // ---------- evidence ----------
            int dupCount = toInt(rep, "dup_count", 0);
            String dupMaster = str(rep, "dup_master");
            String activeInc = str(rep, "active_incident");
            int toggles = toInt(rep, "toggle_count", 0);
            int flapThr = toInt(rep, "flap_threshold", 3);
            String flapMaster = str(rep, "flap_master");
            int parents = toInt(topo, "parent_count", 0);
            String topoMaster = str(topo, "master_alert_id");
            int children = toInt(topo, "child_count", 0);
            String maintWin = str(topo, "maintenance_window");
            String policyId = str(chk, "policy_id");
            Double mean = num(chk, "baseline_mean");
            Double sd = num(chk, "baseline_sd");
            Double sigma = num(chk, "baseline_sigma");
            if (sigma == null) {
                sigma = Double.valueOf(2);
            }
            Double z = null;
            if (mean != null && sd != null && sd.doubleValue() > 0 && value != null) {
                z = Double.valueOf((value.doubleValue() - mean.doubleValue()) / sd.doubleValue());
            }
            Double certDays = num(chk, "cert_days_left");
            String jobStatus = str(chk, "job_trigger_status");
            String cap = str(chk, "maint_cap");
            if (cap == null) {
                cap = "P3";
            }

            // ---------- remediation facts ----------
            String remCode = str(ctx, "remediation_code");
            String remSafety = str(ctx, "rem_safety");
            String remTpl = str(ctx, "rem_params");
            boolean eligible = false;
            if (remCode != null) {
                if ("purge_logs".equals(remCode)) {
                    Double thr = num(chk, "disk_purge_pct");
                    eligible = value != null && value.doubleValue() >= (thr == null ? 85 : thr.doubleValue());
                } else if ("reconnect_jms_provider".equals(remCode)) {
                    eligible = true;
                } else if ("create_renewal_ticket".equals(remCode)) {
                    Double warn = num(chk, "cert_warning_days");
                    eligible = certDays != null && certDays.doubleValue() < (warn == null ? 30 : warn.doubleValue());
                } else if ("reenable_trigger".equals(remCode)) {
                    eligible = "DISABLED".equalsIgnoreCase(jobStatus);
                } else {
                    eligible = true; // approval-based fixes: allowed to be suggested
                }
            }

            // ---------- decision (rule order) ----------
            String action;
            String reason = null;
            String masterId = null;
            boolean flapMasterSelf = false;
            boolean groupInMaint = false;
            boolean baselineUsed = false;

            if ("P1".equals(prio)) {
                action = (children > 0 && parents == 0) ? "GROUP" : "FIRE";
                masterId = parents > 0 ? topoMaster : null;
            } else if (activeInc != null) {
                action = "FIRE";
            } else if (dupCount > 0) {
                action = "SUPPRESS";
                reason = "duplicate";
                masterId = dupMaster;
            } else if (parents > 0) {
                action = "SUPPRESS";
                reason = "topology_child";
                masterId = topoMaster;
            } else if (children > 0) {
                action = "GROUP";
                if (maintWin != null) {
                    groupInMaint = true;
                    if (rank(prio) < rank(cap)) {
                        prio = cap;
                    }
                }
            } else if (maintWin != null) {
                action = "SUPPRESS";
                reason = "maintenance";
            } else if (policyId != null) {
                action = "SUPPRESS";
                reason = "policy";
            } else if (toggles > flapThr) {
                action = "FLAP";
                flapMasterSelf = (flapMaster == null || flapMaster.equals(alertId));
                if (!flapMasterSelf) {
                    reason = "flap";
                    masterId = flapMaster;
                }
            } else if (z != null && Math.abs(z.doubleValue()) <= sigma.doubleValue() && !"CRITICAL".equalsIgnoreCase(severityRaw)) {
                action = "SUPPRESS";
                reason = "baseline";
                baselineUsed = true;
            } else if (remCode != null && "SAFE".equals(remSafety) && eligible) {
                action = "AUTO_RESOLVE";
            } else {
                action = "FIRE";
            }

            boolean quiet = "SUPPRESS".equals(action) || ("FLAP".equals(action) && !flapMasterSelf);

            // ---------- remediation block ----------
            Map<String, Object> rem = new LinkedHashMap<String, Object>();
            String remMode = "NONE";
            String remParams = null;
            if (remCode != null && !quiet) {
                if ("SAFE".equals(remSafety) && eligible) {
                    remMode = "RECOMMENDED";
                } else if ("APPROVAL_REQUIRED".equals(remSafety)) {
                    remMode = "NEEDS_APPROVAL";
                } else {
                    remMode = "NOT_ELIGIBLE";
                }
                if (remTpl != null) {
                    remParams = remTpl.replace("{ci_id}", ciId == null ? "" : ciId)
                            .replace("{resource_name}", str(ctx, "resource_name") == null ? "" : str(ctx, "resource_name"))
                            .replace("{cert_id}", str(chk, "cert_id") == null ? "" : str(chk, "cert_id"))
                            .replace("{days}", certDays == null ? "" : String.valueOf(certDays.longValue()));
                }
            }
            rem.put("code", (remCode != null && !quiet) ? remCode : null);
            rem.put("mode", remMode);
            rem.put("params", remParams);
            rem.put("executed", Boolean.FALSE);

            // ---------- routing ----------
            Map<String, Object> route = null;
            if (routes != null) {
                for (Map<String, Object> r : routes) {
                    if (prio.equals(str(r, "priority"))) {
                        route = r;
                    }
                }
            }
            String pd = route == null ? "warning" : str(route, "pagerduty_severity");
            int ack = route == null ? 0 : toInt(route, "ack_sla_mins", 0);
            List<String> channels = new ArrayList<String>();
            String chStr = route == null ? "teams" : str(route, "notify_channels");
            if (chStr != null) {
                for (String c : chStr.split(",")) {
                    if (!c.trim().isEmpty()) {
                        channels.add(c.trim());
                    }
                }
            }
            boolean ticket = true;
            if (quiet) {
                pd = "none";
                channels.clear();
                ticket = false;
                ack = 0;
            } else if ("AUTO_RESOLVE".equals(action)) {
                pd = "info";
                channels.clear();
                channels.add("teams");
            } else if (groupInMaint) {
                pd = "info";
                channels.remove("pagerduty");
            }
            if (!quiet && activeInc != null) {
                ticket = false;
            }
            Map<String, Object> routing = new LinkedHashMap<String, Object>();
            routing.put("pagerduty_severity", pd);
            routing.put("notify_channels", channels);
            routing.put("ticket_create", Boolean.valueOf(ticket));

            // ---------- evidence block ----------
            Map<String, Object> ev = new LinkedHashMap<String, Object>();
            ev.put("duplicate_of", dupCount > 0 ? dupMaster : null);
            ev.put("linked_incident", activeInc);
            ev.put("maintenance_window", maintWin);
            ev.put("policy_id", policyId);
            ev.put("flap_toggles", Integer.valueOf(toggles));
            ev.put("baseline_z", z == null ? null : Double.valueOf(Math.round(z.doubleValue() * 100.0) / 100.0));
            ev.put("cert_days_left", certDays);

            Map<String, Object> grouped = new LinkedHashMap<String, Object>();
            grouped.put("child_count", Integer.valueOf(children));
            grouped.put("affected_services", str(topo, "affected_services"));
            grouped.put("sample_child_alert_ids", str(topo, "sample_child_alert_ids"));

            // ---------- summary (built here so the model never has to explain) ----------
            String who = cmdbFound ? ciName : ciId;
            String summary;
            if ("AUTO_RESOLVE".equals(action)) {
                summary = "Safe known fix available: " + remCode + (remParams == null ? "" : " (" + remParams + ")") + ". " + type + " on " + who + " is abnormal and no suppression rule applies.";
            } else if ("GROUP".equals(action)) {
                summary = type + " on " + who + " is the root cause of " + children + " other alert(s) within the grouping window."
                        + (groupInMaint ? " A planned maintenance window (" + maintWin + ") is active, so no page is sent." : "");
            } else if ("FLAP".equals(action)) {
                summary = flapMasterSelf ? "Service is flapping (" + toggles + " state changes in the window). This alert starts the flap incident."
                        : "Service is flapping (" + toggles + " state changes in the window). Suppressed under flap incident " + masterId + ".";
            } else if ("SUPPRESS".equals(action)) {
                if ("duplicate".equals(reason)) {
                    summary = "Duplicate of " + masterId + " (same service, type and resource within the duplicate window, no recovery in between).";
                } else if ("topology_child".equals(reason)) {
                    summary = "Symptom of upstream alert " + masterId + ". Suppressed and grouped under it.";
                } else if ("maintenance".equals(reason)) {
                    summary = "Covered by approved maintenance window " + maintWin + ".";
                } else if ("policy".equals(reason)) {
                    summary = "Matches known-benign suppression policy " + policyId + ".";
                } else {
                    summary = "Within normal range for this time (" + (z == null ? "n/a" : String.valueOf(Math.round(z.doubleValue() * 100.0) / 100.0)) + " standard deviations from baseline).";
                }
            } else if ("P1".equals(prio)) {
                summary = "P1 alert on " + who + ": " + type + ". P1 alerts are never suppressed."
                        + (masterId != null ? " Related to upstream alert " + masterId + "." : "")
                        + (activeInc != null ? " Linked to open incident " + activeInc + "." : "");
            } else if (activeInc != null) {
                summary = "Service already has open incident " + activeInc + ". Alert kept and linked, not suppressed.";
            } else {
                summary = type + " on " + who + " needs attention. "
                        + (z == null ? "No baseline is available for this metric." : "Value is " + Math.round(z.doubleValue() * 100.0) / 100.0 + " standard deviations from baseline.");
            }
            if (!cmdbFound) {
                summary = summary + " Note: the service is not registered in the CMDB, so topology and criticality could not be checked.";
            }
            if (!typeKnown) {
                summary = summary + " Note: the alert type is not in the catalog, default priority P3 was used.";
            }

            Map<String, Object> out = new LinkedHashMap<String, Object>();
            out.put("status", "OK");
            out.put("alert_id", alertId);
            out.put("action", action);
            out.put("priority", prio);
            out.put("suppression_reason", reason);
            out.put("master_alert_id", masterId);
            out.put("alert", alert);
            out.put("routing", routing);
            out.put("remediation", rem);
            out.put("grouped", grouped);
            out.put("evidence", ev);
            out.put("summary", summary);
            pipeline.put("outO", toJson(out));
        } catch (Exception e) {
            LOGGER.error("analyzeAlert failed", e);
            pipeline.put("outO", errorJson(alertId, "ERROR", "Alert analysis could not be completed: " + safe(e.getMessage())));
        }
        return false; // false = no error, true = error (we never return true)
    }

    // ---------------- helpers ----------------

    private int rank(String p) {
        try {
            return Integer.parseInt(p.substring(1));
        } catch (Exception e) {
            return 3;
        }
    }

    @SuppressWarnings("unchecked")
    private Map<String, Object> asMap(Object o) {
        if (o instanceof Map) {
            return (Map<String, Object>) o;
        }
        if (o instanceof List) {
            List<?> l = (List<?>) o;
            if (!l.isEmpty() && l.get(0) instanceof Map) {
                return (Map<String, Object>) l.get(0);
            }
        }
        return null;
    }

    @SuppressWarnings("unchecked")
    private List<Map<String, Object>> asList(Object o) {
        List<Map<String, Object>> res = new ArrayList<Map<String, Object>>();
        if (o instanceof List) {
            for (Object x : (List<?>) o) {
                if (x instanceof Map) {
                    res.add((Map<String, Object>) x);
                }
            }
        } else if (o instanceof Map) {
            res.add((Map<String, Object>) o);
        }
        return res;
    }

    // Returns null for missing, blank or the text "null".
    private String str(Map<String, Object> m, String k) {
        if (m == null) {
            return null;
        }
        Object v = m.get(k);
        if (v == null) {
            v = m.get(k.toUpperCase());
        }
        if (v == null) {
            return null;
        }
        String s = String.valueOf(v).trim();
        if (s.isEmpty() || "null".equalsIgnoreCase(s)) {
            return null;
        }
        return s;
    }

    private Double num(Map<String, Object> m, String k) {
        String s = str(m, k);
        if (s == null) {
            return null;
        }
        try {
            return Double.valueOf(new BigDecimal(s).doubleValue());
        } catch (Exception e) {
            return null;
        }
    }

    private boolean flag(Map<String, Object> m, String k) {
        String s = str(m, k);
        return s != null && ("1".equals(s) || "true".equalsIgnoreCase(s));
    }

    private int toInt(Map<String, Object> m, String k, int dflt) {
        Double d = num(m, k);
        return d == null ? dflt : (int) Math.round(d.doubleValue());
    }

    private String safe(String s) {
        if (s == null) {
            return "unknown error";
        }
        return s.replace("\\", "\\\\").replace("\"", "'").replace("\n", " ").replace("\r", " ");
    }

    private String errorJson(String alertId, String status, String message) {
        Map<String, Object> o = new LinkedHashMap<String, Object>();
        o.put("status", status);
        o.put("alert_id", (alertId == null || alertId.isEmpty()) ? null : alertId);
        o.put("action", null);
        o.put("priority", null);
        o.put("suppression_reason", null);
        o.put("master_alert_id", null);
        o.put("alert", null);
        o.put("routing", null);
        o.put("remediation", null);
        o.put("grouped", null);
        o.put("evidence", null);
        o.put("summary", message);
        return toJson(o);
    }

    @SuppressWarnings("unchecked")
    private String toJson(Object o) {
        if (o == null) {
            return "null";
        }
        if (o instanceof Map) {
            StringBuilder sb = new StringBuilder("{");
            boolean first = true;
            for (Map.Entry<String, Object> e : ((Map<String, Object>) o).entrySet()) {
                if (!first) {
                    sb.append(",");
                }
                first = false;
                sb.append("\"").append(esc(e.getKey())).append("\":").append(toJson(e.getValue()));
            }
            return sb.append("}").toString();
        }
        if (o instanceof List) {
            StringBuilder sb = new StringBuilder("[");
            boolean first = true;
            for (Object x : (List<Object>) o) {
                if (!first) {
                    sb.append(",");
                }
                first = false;
                sb.append(toJson(x));
            }
            return sb.append("]").toString();
        }
        if (o instanceof Boolean) {
            return o.toString();
        }
        if (o instanceof Number) {
            double d = ((Number) o).doubleValue();
            if (Double.isNaN(d) || Double.isInfinite(d)) {
                return "null";
            }
            if (d == Math.rint(d) && Math.abs(d) < 1e15) {
                return String.valueOf((long) d);
            }
            return BigDecimal.valueOf(d).toPlainString();
        }
        return "\"" + esc(String.valueOf(o)) + "\"";
    }

    private String esc(String s) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < s.length(); i++) {
            char ch = s.charAt(i);
            if (ch == '\\') {
                sb.append("\\\\");
            } else if (ch == '"') {
                sb.append("\\\"");
            } else if (ch == '\n') {
                sb.append("\\n");
            } else if (ch == '\r') {
                sb.append("\\r");
            } else if (ch == '\t') {
                sb.append("\\t");
            } else if (ch < 0x20) {
                sb.append(String.format("\\u%04x", (int) ch));
            } else {
                sb.append(ch);
            }
        }
        return sb.toString();
    }
}
```

</details>

---

## Tips

- **Read, then null-check.** Values you read from the pipeline can be missing. Check them before using them.
- **Stop with an error or continue.** Throwing `INTException("CODE", status)` stops the service with that error. Returning `false` continues the flow. Example 2 shows a third option: return the error inside the result so the next node still gets a valid value.
- **Build it once.** If the next node needs a SQL statement, a JSON string or a final result, build it in the custom node and reference it with `$`.
- **Escape what you build.** When you put request values into SQL or JSON in code, escape them first.
- **Keep keys clear.** Use one key per output, and put related fields inside a Map so they can be reached with `$key.field`.