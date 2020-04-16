### ACCESS_CARTA_DEFAULT
1. REGISTER_VIEWER ==>
  * session_id = ""
  * api_key = ""
  * client_feature_flags = 5

2. REGISTER_VIEWER_ACK <==
  * session_id
  * success
  * message
  * session_type
  * server_feature_flags
  * user_preferences
  * user_layouts

3. Verify
  * session_id is not empty
  * success == True
  * message == ""
  * session_type == 0
  * server_feature_flags == 0
  * user_preferences == ""
  * user_layouts == "" 