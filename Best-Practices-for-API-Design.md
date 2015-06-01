### **Practicable:**

**Plural version of Resource name, unless recourse is a singleton**

**Return appropriate HTTP status codes**

	•	see: https://tools.ietf.org/html/rfc7231#section-6

**Keep JSON minified in all responses**

	•	{„beta“:false,“email“:“alice@example.com“,“id“: “01234567-89ab-cdef-0123-456789abcdef“,“created_at“:“2012-01-01T12:00:00Z“} (all in one line, no unnecessary  blanks)

	•	optionally: provide a way to retrieve verbose (pretty) response

**Use downcased and dash-separated path names**

	•	e.g. „service-api.com/users"
**Use downcased and underscore-separated attributes (allows writing attributes without quotes in JavaScript)**

	•	e.g. „service_class: „first""

**Accept serialized JSON in request bodies (PUT / PATCH / POST)**

	•	symmetry with JSON-serialized response-bodies

**Do not accept only names to the exclusion of IDs**

	•	e.g. „https://service.com/apps/{app_id_or_name}“
	•	e.g. „https://service.com/apps/UUID“
	•	e.g. „https://service.com/apps/www-prod“

### **Additive:**

**Require TLS for all requests:**

	•	simply do not respond to requests from http or port 80
	•	if not possible due to environment: answer with 403 forbidden
	•	bad: redirects (allows bad client behavior)

**Require version in Accept Headers**

	•	avoid default versions
	•	e.g. „Accept: application/json; version=3“

**Include ETag in Header (specific version of response)**

	•	ETag-Header should be included in all responses, in order to identify version of returned resource
	•	can be used to update cache

**Request-IDs**

	•	include in every API response (populated with UUID)
	•	mechanism to trace, diagnose and debug requests

**Minimize Path Nesting**

	•	Limit nesting depth by preferring to locate resources at the root path
	•	use nesting to indicate scoped collections
	•	e.g. „/orgs/{org_id}/apps/{app_id}/dynos/{dyno_id}“
		◦	/orgs/{org_id}
		◦	/orgs/{org_id}/apps
		◦	/apps/{app_id}
		◦	/apps/{app_id}/dynos
		◦	/dynos/{dyno_id}

**Provide recourse UUIDS**

	•	Render UUIDs in downcased 8-4-4-4-12 format
	•	e.g. „id“: “01234567-89ab-cdef-0123-456789sbcdef"
	•	globally unique

**standard timestamps**

	•	"created_at" and „updated_at"
	•	e.g. „created_at“: „2015-01-01T12:00:00Z"
	•	only for reasonable resources

**Use UTC time formats in ISO8601**

	•	„2012-01-01T12:00:00Z“

**Serialize foreign key references with a nested object**

	•	allows to inline more information about related recourse

**Generate structured errors**

	•	machine-readable error id, human-readable error message, (optional url pointing to further information)
	•	e.g. 
		◦	„id“: „rate_limit“,
		◦	„message“: „Account reached its API rate limit.“,
		◦	„url“: „https://docs.service.com/rate-limits“

**Show rate limit status**

	•	e.g. token bucket algorithm to quantify request limits (http://en.wikipedia.org/wiki/Token_bucket)
	•	return remaining number of request tokens in RateLimit-Remaining

**Provide machine-readable JSON schema**

	•	provide schema to exactly specify API
	•	see https://github.com/interagent/prmd

**Provide human-readable docs**

	•	human-readable documentation for developers
	•	overview over:
		◦	Authentication
		◦	stability and versioning
		◦	request and response headers
		◦	error serialization format
		◦	examples of API-usage

**Provide executable examples**

**Describe stability**

	•	describe maturity and stability through prototype/development/production flags
	•	no backward changes within production-ready and stable API; changes with new API an incremented version number