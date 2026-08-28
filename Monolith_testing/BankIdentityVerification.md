Нужно зайти на бекофис KYCAID
Нужно взять какую-то из форм и переключить на свой стейдж 
поменять хеши в url
При открытой форме в url взять код формы вставить в APP_KYCAID_FORM_ID_MANUAL


вставить в env в конец
APP_KYCAID_FORM_ID_MANUAL='fe7b09100e5c494a79191029c2ef13f6361e' <= пример
APP_KYCAID_TOKEN='bd0ae488011a81468118a0c50d7c3b78507f' <= оригинал можно подставлять так


Подменить сигнатуру на методе
до
$request->setSignature($_SERVER['HTTP_X_DATA_INTEGRITY']);
$request->setSignatureExpected(ServiceContainer::get(KycaidSignHelper::class)->getVerifySign($requestData));
после
$signatureExpected = ServiceContainer::get(KycaidSignHelper::class)->getVerifySign($requestData);
$request->setSignature($signatureExpected);
$request->setSignatureExpected($signatureExpected);

Добавить в базу для пользователя

insert into player_identity_verification (player_id, provider, status) values (2, 'kycaid', 'pending');

insert into player_options (player_id, name, value) values (2, 'identityVerificationKycaidData', '{"applicantId":"98cd74240511d6408f0bce49896bf309b749","verifications":{"df23425e041c0640c008de59d3908de6abb5":"kycaid"},"requestUrls":{"kycaid":"https:\/\/forms.kycaid.com\/30fe1007000de64366098719170eb7dca480"},"verificationsCount":{"kycaid":1}}') on conflict (player_id, name) do update set value = excluded.value;

Запрос

https://qavxvrbcto-cb.stage.ntgdev.com/identity-verification/bank/kycaid/ <= подставить свой стейдж

Headers:
 - Content-type : application/json

Тело:
{
"type": "VERIFICATION_COMPLETED",
"request_id": "bdd104680622c647e40b4ac9b7fcf15779e1",
"verification_id": "df23425e041c0640c008de59d3908de6abb5",
"applicant_id": "98cd74240511d6408f0bce49896bf309b749",
"form_id": "fe7b09100e5c494a79191029c2ef13f6361e",
"form_token": "30fe1007000de64366098719170eb7dca480",
"status": "completed",
"verified": true,
"verifications": {
"profile": {"verified": true, "comment": "", "decline_reasons": []},
"document": {"verified": true, "comment": "", "decline_reasons": []},
"tax_id": {"verified": true, "comment": "", "decline_reasons": []},
"address": {"verified": true, "comment": "", "decline_reasons": []},
"database_screening": {"verified": true, "comment": "", "decline_reasons": [], "databases": []}
},
"applicant": {
"applicant_id": "98cd74240511d6408f0bce49896bf309b749",
"external_applicant_id": "qPm2829022",
"type": "PERSON",
"created_at": "2026-06-09 11:48:06",
"profile_status": "valid",
"first_name": "Богдан",
"origin_first_name": "Богдан",
"middle_name": "Романович",
"origin_middle_name": "Романович",
"last_name": "Воліцький",
"origin_last_name": "Воліцький",
"residence_country": "UA",
"nationality": "UA",
"dob": "1994-03-23",
"gender": "M",
"custom_field_1": "19940323-09457",
"person_id": 57670361,
"decline_reasons": [],
"addresses": [
{
"address_id": "c7acdf610dc8464fed085009fa3e4255b957",
"type": "REGISTERED",
"status": "valid",
"country": "UA",
"state_or_province": "Київ",
"city": "Київ",
"postal_code": "39328",
"street_name": "Центральна",
"building_number": "2",
"created_at": "2026-06-09 11:50:56",
"decline_reasons": []
}
],
"documents": [
{
"document_id": "805b5b4c0e38864eb00acd995579a53466ee",
"type": "TAX_ID_NUMBER",
"provider": "MANUAL",
"status": "valid",
"document_number": "3441508578",
"created_at": "2026-06-09 11:49:36",
"decline_reasons": []
},
{
"document_id": "79dee744056f6649ec08c739d2ff37adab58",
"type": "GOVERNMENT_ID",
"provider": "MANUAL",
"status": "valid",
"document_number": "003784153",
"additional_number": "3441508578",
"issue_date": "2019-08-19",
"expiry_date": "2029-08-19",
"issuing_authority": "2621",
"created_at": "2026-06-09 11:48:53",
"decline_reasons": []
}
],
"verification_status": "valid",
"verifications_count": 1
},
"client_info": {
"ip": "195.201.206.20"
},
"verification_statuses": {
"duplicates": []
}
}


Из этого запроса мы берем applicant->external_applicant_id и отрезаем router префикс в начале (3 символа) - так получаем логин игрока по которому находим чья эта верификация
По verification_id находим по этому же игроку из player_options какой провайдер
Так что если будешь менять то обрати внимание на эти параметры.

Ну и статус самой верификации должен быть не завершекн чтобы мы обработали колбек, так что лучше ставить pending