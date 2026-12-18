# Synthetic examples

These reports were written from scratch to show the input and output format. They are not taken from, or edited
from, any patient record. Items that do not apply to a primary site are not extracted for that site.

Values: `yes` / `no` / `not_stated`; vessels `invasion` / `abutment` / `no_contact` / `not_stated`;
regional lymph nodes `yes` / `no` / `indeterminate` / `not_stated`.

---

## 1. Perihilar cholangiocarcinoma

**Report.** Enhancing periductal mass at the hepatic hilum involving the confluence of the right and left hepatic
ducts and extending to the right second-order confluence. The left second-order confluence is spared. The right
hepatic artery is encased by the mass. The main and left portal veins are patent without contact. A 1.2 cm enhancing
lymph node in the hepatoduodenal ligament. No hepatic or peritoneal metastasis.

```json
{"bismuth": "IIIa", "rt_2nd_confluence": "yes", "lt_2nd_confluence": "no",
 "rt_hepatic_a": "invasion", "lt_hepatic_a": "no_contact", "proper_hepatic_a": "not_stated",
 "main_portal_v": "no_contact", "rt_portal_v": "not_stated", "lt_portal_v": "no_contact",
 "regional_ln": "yes", "distant_metastasis": "no"}
```

**Stage (AJCC 8th):** III (T3, ipsilateral hepatic artery; N1) · **Resectability:** resectable

---

## 2. Intrahepatic cholangiocarcinoma

**Report.** A 6.5 cm lobulated mass with peripheral rim enhancement in segments 5 and 8, with two satellite nodules
in segment 6. No lesion in the left lobe. The right portal vein is abutted by the mass; the main portal vein is
patent. No enlarged lymph node. Multiple small nodules in both lungs, suggestive of metastasis.

```json
{"tumor_number": "multiple", "bilobar": "no",
 "rt_portal_v": "abutment", "main_portal_v": "no_contact",
 "regional_ln": "no", "distant_metastasis": "yes"}
```

**Stage (AJCC 8th):** IV · **Resectability:** metastatic

---

## 3. Gallbladder cancer

**Report.** Irregular wall thickening of the gallbladder fundus with a 3 cm mass directly invading the adjacent
liver (segment 5) by about 1 cm. The fat plane with the duodenum and colon is preserved. No serosal perforation.
The common hepatic artery and portal vein are intact. A 1.0 cm lymph node along the cystic duct. No distant
metastasis.

```json
{"liver_invasion": "yes", "adjacent_organs": "no", "serosa_perforation": "no",
 "common_hepatic_a": "no_contact", "main_portal_v": "no_contact",
 "regional_ln": "yes", "distant_metastasis": "no"}
```

**Stage (AJCC 8th):** III · **Resectability:** resectable

---

## 4. Distal cholangiocarcinoma

**Report.** Abrupt narrowing of the intrapancreatic common bile duct with a 1.8 cm enhancing wall thickening and
upstream biliary dilatation. The superior mesenteric vein and artery are free. No enlarged lymph node. Liver and
peritoneum are unremarkable.

```json
{"smv": "no_contact", "sma": "no_contact", "celiac_a": "not_stated", "common_hepatic_a": "not_stated",
 "regional_ln": "no", "distant_metastasis": "no"}
```

**Stage (AJCC 8th):** I–II · **Resectability:** resectable

---

## 5. Ampulla of Vater cancer

**Report.** A 2.2 cm enhancing mass at the ampulla with dilatation of both the common bile duct and the pancreatic
duct (double duct sign). Fat plane with the superior mesenteric vessels is preserved. Indeterminate 0.8 cm
peripancreatic lymph node. No liver metastasis.

```json
{"smv": "no_contact", "sma": "no_contact",
 "regional_ln": "indeterminate", "distant_metastasis": "no"}
```

**Stage (AJCC 8th):** I–II · **Resectability:** resectable
