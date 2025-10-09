# [Home](https://github.com/L02-Abc/lostfound-docs/wiki)
# Lost & Found HCMUT — MVP Features

## Must-have MVP features list
- **User registration & verification (University email OTP only)**  
- **Anonymous alias for public display**  
- **Different "threads" for each building in the campus (H1, H2, H3, H6)**  
- **Structured post form (building, floor, nearest room, time, images, optional name, description)**  
- **Subscribe/unsubscribe to thread + push notification on new posts if subscribed**  
- **Post status lifecycle (OPEN / HANDED_TO_SECURITY / RETURNED)**  
- **Claim submission (claim_text + contact_info)**  
- **Reporter verify claim (accept → RETURNED; reject → remain; multiple claims → auto HAND_TO_SECURITY)**  
- **Audit logs for create/claim/accept/hand-to-security**  
- **Reporting/flagging system (store reports for admin)**  
- **Archiving policy (archive posts after X days)**  

---

## Impact–Effort matrix

Visual reference for prioritizing MVP features.

|                      | **Low Effort**                          | **High Effort**                          |
|----------------------|------------------------------------------|------------------------------------------|
| **High Impact**      | 🟩 **Quick Wins** <br>• User registration & OTP  <br>• Structured post  <br>• Building threads  <br>• Claim submission  <br>• Anonymous alias  <br>• Audit logs  <br>• Archiving job  | 🟦 **Major Projects** <br>• Subscribe & push notifications  <br>• Post lifecycle transitions <br>• Reporting & admin lookup  |
| **Low Impact**       | 🟨 **Fill-ins** <br>• Minor UI polish <br>• Additional filtering options | 🟥 **Thankless Tasks** <br>• In-app realtime chat  <br>• SSO / student card integration (future idea) |

**Explanation:**  
- **Quick Wins:** Core user value with minimal engineering effort. Implement first (MVP).  
- **Major Projects:** Needed for robust experience but require more time; still part of MVP scope.  
- **Fill-ins:** Nice-to-have quality features that can wait until post-MVP.  
- **Thankless Tasks:** High effort, low immediate value — explicitly deferred.

**Why these are chosen:**  
- The **Quick Wins** (low effort, high impact) deliver the core value: structured reporting + ability to claim, which differentiates this app from other social medias.  
- **Major items** (subscribe/push, lifecycle, admin tools) are essential for usability and dispute resolution.  
- Other high-effort features such as **Realtime chat, SSO integration, realtime locating etc.** are intentionally deferred to post-MVP.

---

## MVP Feature Explanations 

### **Registration & verification (Email OTP)**
**Why:** Ensure user authenticity while still preserving anonymity.  
**Done when:** User registers with university email, receives OTP, verifies successfully, and is assigned a unique alias (for example: Student#1234).

### **Structured post form**
**Why:** Ensure consistent, non-redundant information across all posts and prevent spams.  
**Done when:** Reporter submits post with building + floor + nearest room where the lost item was found + time + at least one image.

### **Claim submission**
**Why:** Simplifies claiming flow without complex messaging.  
**Done when:** Claimer submits `claim_text` which describes exactly the item (to prove ownershiP) and `contact_info`; claim appears under reporter’s post with PENDING status.

### **Post lifecycle + auto-escalation**
**Why:** Defines structured process to avoid disputes.  
**Done when:** Post transitions:  
`OPEN → HAND_TO_SECURITY (auto if > 1 claim) → RETURNED (accepted)`.

### **Subscribe & push notifications**
**Why:** Keeps users updated on new posts in buildings they care about.  
**Done when:** User receives notifications within seconds of new posts in subscribed threads.

### **Audit logs & admin lookup**
**Why:** Provides accountability and traceability.  
**Done when:** Each action (create, claim, accept, handover) is logged and retrievable by admin.

### **Reporting/Flagging system**
**Why:** Provides reliability, somewhat prevent bad behaviors such as scam, blackmail etc.  
**Done when:** Reporter flags false claims or claimer flags fraud reporter.

---
[⬅️ Back to Home](./Home)