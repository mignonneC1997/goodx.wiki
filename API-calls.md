# GoodX API calls!

In this section I use proxy setup to bypass CORS and HttpInterceptor to add Bearer Authorization

#### URL and proxy setup:

### URL:
* DEV environment:
  production: false,
  urlWeb: '/api/',
  urlNative: 'https://dev_interview.qagoodx.co.za/api/'
* STAGING environment:
  production: false,
  urlWeb: '/api/',
  urlNative: 'https://dev_interview.qagoodx.co.za/api/'
* PRODUCTION environment:
  production: true,
  urlWeb: '/api/',
  urlNative: 'https://dev_interview.qagoodx.co.za/api/'

### PROXY:

* "/api": {
    "target": "https://dev_interview.qagoodx.co.za",
    "secure": false,
    "changeOrigin": true,
    "pathRewrite":{
      "^/api/(.*)$": "https://dev_interview.qagoodx.co.za/api/$1"
    }
  }


#### Services:

* AuthService
* BookingsService
* HttpHeaderService
* PatientsService
* StorageService
* ToastmessageService

#### Calls:

* loginWeb - POST (environment.urlWeb + 'session')
* loginNative - POST (environment.urlNative + 'session')
* bookingWeb - GET (environment.urlWeb + 'booking?fields=["entity_uid","diary_uid","booking_type_uid","booking_status_uid","patient_uid","start_time","duration","treating_doctor_uid","reason","invoice_nr","cancelled","debtor","location_uid","meta_data","updated_at"]')
* bookingsNative GET (environment.urlNative + 'booking?fields=["entity_uid","diary_uid","booking_type_uid","booking_status_uid","patient_uid","start_time","duration","treating_doctor_uid","reason","invoice_nr","cancelled","debtor","location_uid","meta_data","updated_at"]')
* updateBookingWeb - PUT (environment.urlWeb + `booking/${uid}`)
* updateBookingNative - PUT (environment.urlNative + `booking/${uid}`)
* removeBookingWeb - PUT (environment.urlWeb + `booking/${uid}`)
* removeBookingNative - PUT (environment.urlNative + `booking/${uid}`)
* bookingTypesWeb - GET (environment.urlWeb + booking_type?fields=["uid","entity_uid","diary_uid","name","booking_status_uid","disabled","uuid"]')
* bookingTypesNative - GET (environment.urlNative + 'booking_type?fields=["uid","entity_uid","diary_uid","name","booking_status_uid","disabled","uuid"]')
* bookingStatusWeb - GET (environment.urlWeb + 'booking_status?fields=["uid","entity_uid","diary_uid","name","next_booking_status_uid","is_arrived","is_final", "disabled"]')
* bookingStatusNative - GET (environment.urlNative + 'booking_status?fields=["uid","entity_uid","diary_uid","name","next_booking_status_uid","is_arrived","is_final", "disabled"]')
* makeBookingWeb - POST (environment.urlWeb + 'booking')
* makeBookingNative - POST (environment.urlNative + 'booking')
* patientsWeb - GET (environment.urlWeb + 'patient?fields=["entity_uid","id","debtor_uid","name","surname","initials","title","date_of_birth","mobile_no","gender","benefit_check","id_no","email","file_no","dependant_no","dependant_type","acc_identifier","private"]')
* patientsNative - GET (environment.urlNative + 'patient?fields=["entity_uid","id","debtor_uid","name","surname","initials","title","date_of_birth","mobile_no","gender","benefit_check","id_no","email","file_no","dependant_no","dependant_type","acc_identifier","private"]')