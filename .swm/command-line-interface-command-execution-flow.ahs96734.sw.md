---
title: Command-line interface command execution flow
---
This document describes the flow of executing command-line interface commands. It explains how the system safely writes files, resolves commands to specific actions, and executes those actions with proper validation and context. The flow also includes listing available commands and handling errors to provide feedback to the user.

# Where is this flow used?

This flow is used multiple times in the codebase as represented in the following diagram:

(Note - these are only some of the entry points of this flow)

```mermaid
graph TD;
      331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type)

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module)

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions)

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(lapis/cmd/nginx.lua::attach_server)

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for)

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(lapis/cmd/actions.lua::server)

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new)

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(lapis/cmd/nginx.lua::send_signal)

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(lapis/cmd/nginx.lua::send_hup)

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(lapis/cmd/nginx.lua::send_term)

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(lapis/cmd/path.lua::exec)

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message)

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error)

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context)

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(lapis/cmd/actions.lua::write):::mainFlowStyle

331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(lapis/cmd/actions.lua::execute_safe) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type)

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module)

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions)

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(lapis/cmd/nginx.lua::attach_server)

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for)

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(lapis/cmd/actions.lua::server)

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new)

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(lapis/cmd/nginx.lua::send_signal)

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(lapis/cmd/nginx.lua::send_hup)

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(lapis/cmd/nginx.lua::send_term)

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(lapis/cmd/path.lua::exec)

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message)

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error)

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context)

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(lapis/cmd/actions.lua::write):::mainFlowStyle

04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message)

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type)

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module)

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions)

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(lapis/cmd/nginx.lua::attach_server)

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for)

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(lapis/cmd/actions.lua::server)

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new)

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(lapis/cmd/nginx.lua::send_signal)

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(lapis/cmd/nginx.lua::send_hup)

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(lapis/cmd/nginx.lua::send_term)

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(lapis/cmd/path.lua::exec)

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error)

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context)

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(lapis/cmd/actions.lua::write):::mainFlowStyle

e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error)

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message)

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type)

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module)

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions)

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(lapis/cmd/nginx.lua::attach_server)

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for)

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(lapis/cmd/actions.lua::server)

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new)

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(lapis/cmd/nginx.lua::send_signal)

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(lapis/cmd/nginx.lua::send_hup)

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(lapis/cmd/nginx.lua::send_term)

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(lapis/cmd/path.lua::exec)

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context)

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(lapis/cmd/actions.lua::write):::mainFlowStyle

226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error)

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message)

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type)

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module)

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions)

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(lapis/cmd/nginx.lua::attach_server)

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for)

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(lapis/cmd/actions.lua::server)

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new)

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(lapis/cmd/nginx.lua::send_signal)

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(lapis/cmd/nginx.lua::send_hup)

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(lapis/cmd/nginx.lua::send_term)

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(lapis/cmd/path.lua::exec)

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context)

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(lapis/cmd/actions.lua::write):::mainFlowStyle

ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context)

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error)

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message)

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type)

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module)

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions)

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(lapis/cmd/nginx.lua::attach_server)

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for)

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(lapis/cmd/actions.lua::server)

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new)

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(lapis/cmd/nginx.lua::send_signal)

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(lapis/cmd/nginx.lua::send_hup)

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(lapis/cmd/nginx.lua::send_term)

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(lapis/cmd/path.lua::exec)

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(lapis/cmd/actions.lua::write):::mainFlowStyle

76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(lapis/cmd/actions.lua::write):::mainFlowStyle

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context)

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error)

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message)

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type)

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module)

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions)

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(lapis/cmd/nginx.lua::attach_server)

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for)

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(lapis/cmd/actions.lua::server)

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new)

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(lapis/cmd/nginx.lua::send_signal)

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(lapis/cmd/nginx.lua::send_hup)

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(lapis/cmd/nginx.lua::send_term)

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(lapis/cmd/path.lua::exec)

67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type)

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module)

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions)

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(lapis/cmd/nginx.lua::attach_server)

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for)

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(lapis/cmd/actions.lua::server)

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new)

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(lapis/cmd/nginx.lua::send_signal)

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(lapis/cmd/nginx.lua::send_hup)

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(lapis/cmd/nginx.lua::send_term)

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(lapis/cmd/path.lua::exec)

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message)

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error)

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context)

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(lapis/cmd/actions.lua::write):::mainFlowStyle

553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type)

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module)

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions)

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(lapis/cmd/nginx.lua::attach_server)

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for)

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(lapis/cmd/actions.lua::server)

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new)

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(lapis/cmd/nginx.lua::send_signal)

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(lapis/cmd/nginx.lua::send_hup)

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(lapis/cmd/nginx.lua::send_term)

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(lapis/cmd/path.lua::exec)

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message)

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error)

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context)

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(lapis/cmd/actions.lua::write):::mainFlowStyle

0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(lapis/cmd/actions.lua::get_server_module)

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions)

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(lapis/cmd/actions.lua::get_server_type)

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(lapis/cmd/nginx.lua::attach_server)

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for)

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(lapis/cmd/actions.lua::server)

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new)

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(lapis/cmd/nginx.lua::send_signal)

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(lapis/cmd/nginx.lua::send_hup)

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(lapis/cmd/nginx.lua::send_term)

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(lapis/cmd/path.lua::exec)

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message)

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(lapis/cmd/actions.lua::format_error)

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(lapis/cmd/actions.lua::get_action):::mainFlowStyle

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(lapis/cmd/actions.lua::check_context)

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(lapis/cmd/actions.lua::write):::mainFlowStyle

b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(lapis/cmd/actions.lua::get_server_actions) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty)

87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(lapis/cmd/cqueues.lua::start)

87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec)

87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty)

f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(lapis/cmd/cqueues.lua::start)

f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec)

f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(lapis/cmd/cqueues.lua::start) --> 2b919f1415221c5cd0f34ee8af1e4c76a895ea04f2eef63f3acb660625f412e7(lapis/cmd/cqueues.lua::start_server)

2b919f1415221c5cd0f34ee8af1e4c76a895ea04f2eef63f3acb660625f412e7(lapis/cmd/cqueues.lua::start_server) --> b9c3b86351c459147c52197efed098ee2ec00dee79e0844fd9d05a76e960b416(lapis/cmd/cqueues.lua::create_server)

2b919f1415221c5cd0f34ee8af1e4c76a895ea04f2eef63f3acb660625f412e7(lapis/cmd/cqueues.lua::start_server) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(lapis/cmd/cqueues.lua::start)

b9c3b86351c459147c52197efed098ee2ec00dee79e0844fd9d05a76e960b416(lapis/cmd/cqueues.lua::create_server) --> 37578ab0d229b5e3efad5310fe298cbfbf3a3e0ffd3925782ed72b60d2df7cd7(lapis/cmd/cqueues.lua::dispatch)

b9c3b86351c459147c52197efed098ee2ec00dee79e0844fd9d05a76e960b416(lapis/cmd/cqueues.lua::create_server) --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(lapis/cmd/actions.lua::write):::mainFlowStyle

37578ab0d229b5e3efad5310fe298cbfbf3a3e0ffd3925782ed72b60d2df7cd7(lapis/cmd/cqueues.lua::dispatch) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new)

37578ab0d229b5e3efad5310fe298cbfbf3a3e0ffd3925782ed72b60d2df7cd7(lapis/cmd/cqueues.lua::dispatch) --> 37578ab0d229b5e3efad5310fe298cbfbf3a3e0ffd3925782ed72b60d2df7cd7(lapis/cmd/cqueues.lua::dispatch)

1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new) --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for)

1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new) --> 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(lapis/cmd/nginx.lua::start_nginx)

1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new) --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle

1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new) --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message)

730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty)

730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(lapis/cmd/cqueues.lua::start)

730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec)

730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(lapis/cmd/cqueues.lua::start)

76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec)

76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty)

76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec)

4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(lapis/cmd/cqueues.lua::start)

4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty)

4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(lapis/cmd/actions.lua::write):::mainFlowStyle

20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(lapis/cmd/nginx.lua::start_nginx) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec)

20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(lapis/cmd/nginx.lua::start_nginx) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(lapis/cmd/nginx.lua::start_nginx) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(lapis/cmd/cqueues.lua::start)

20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(lapis/cmd/nginx.lua::start_nginx) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty)

20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(lapis/cmd/nginx.lua::start_nginx) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(lapis/cmd/nginx.lua::start_nginx) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(lapis/cmd/nginx.lua::start_nginx) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(lapis/cmd/nginx.lua::start_nginx) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(lapis/cmd/nginx.lua::attach_server) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty)

e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(lapis/cmd/nginx.lua::attach_server) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(lapis/cmd/cqueues.lua::start)

e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(lapis/cmd/nginx.lua::attach_server) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec)

e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(lapis/cmd/nginx.lua::attach_server) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(lapis/cmd/nginx.lua::attach_server) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(lapis/cmd/nginx.lua::attach_server) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(lapis/cmd/nginx.lua::attach_server) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(lapis/cmd/nginx.lua::attach_server) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(lapis/cmd/actions.lua::server) --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(lapis/cmd/nginx.lua::write_config_for)

0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(lapis/cmd/actions.lua::server) --> 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(lapis/cmd/nginx.lua::start_nginx)

0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(lapis/cmd/actions.lua::server) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(lapis/cmd/actions.lua::server) --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(lapis/cmd/actions.lua::write_file_safe):::mainFlowStyle

0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(lapis/cmd/actions.lua::server) --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(lapis/cmd/actions.lua::fail_with_message)

c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(lapis/cmd/nginx.lua::send_signal) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(lapis/cmd/nginx.lua::send_signal) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec)

c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(lapis/cmd/nginx.lua::send_signal) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(lapis/cmd/cqueues.lua::start)

c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(lapis/cmd/nginx.lua::send_signal) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty)

c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(lapis/cmd/nginx.lua::send_signal) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(lapis/cmd/nginx.lua::send_signal) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(lapis/cmd/nginx.lua::send_signal) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(lapis/cmd/nginx.lua::send_signal) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(lapis/cmd/nginx.lua::send_hup) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(lapis/cmd/nginx.lua::send_hup) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec)

6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(lapis/cmd/nginx.lua::send_hup) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(lapis/cmd/cqueues.lua::start)

6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(lapis/cmd/nginx.lua::send_hup) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty)

6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(lapis/cmd/nginx.lua::send_hup) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(lapis/cmd/nginx.lua::send_hup) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(lapis/cmd/nginx.lua::send_hup) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(lapis/cmd/nginx.lua::send_hup) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(lapis/cmd/nginx.lua::send_term) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(lapis/cmd/nginx.lua::send_term) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec)

96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(lapis/cmd/nginx.lua::send_term) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(lapis/cmd/cqueues.lua::start)

96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(lapis/cmd/nginx.lua::send_term) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty)

96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(lapis/cmd/nginx.lua::send_term) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(lapis/cmd/nginx.lua::send_term) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(lapis/cmd/nginx.lua::send_term) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(lapis/cmd/nginx.lua::send_term) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(lapis/cmd/path.lua::exec) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

3fa2e17bdcec29ddc5a431b25a00c26f3976cc9311a0aef7c573818c10f429e5(lapis/cmd/nginx.lua::__call) --> 2fdfaf69cadccecb1c9300bade929d0f487e1de1c2f0d34999fc7b67467f9f50(lapis/cmd/nginx.lua::__init)

2fdfaf69cadccecb1c9300bade929d0f487e1de1c2f0d34999fc7b67467f9f50(lapis/cmd/nginx.lua::__init) --> 552bb93e04f474c1fe0c016b608149dd177ba6ef148d60770d7295ed7dba23a0(lapis/cmd/nginx.lua::set_base_path)

552bb93e04f474c1fe0c016b608149dd177ba6ef148d60770d7295ed7dba23a0(lapis/cmd/nginx.lua::set_base_path) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec)

552bb93e04f474c1fe0c016b608149dd177ba6ef148d60770d7295ed7dba23a0(lapis/cmd/nginx.lua::set_base_path) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

552bb93e04f474c1fe0c016b608149dd177ba6ef148d60770d7295ed7dba23a0(lapis/cmd/nginx.lua::set_base_path) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(lapis/cmd/cqueues.lua::start)

552bb93e04f474c1fe0c016b608149dd177ba6ef148d60770d7295ed7dba23a0(lapis/cmd/nginx.lua::set_base_path) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty)

552bb93e04f474c1fe0c016b608149dd177ba6ef148d60770d7295ed7dba23a0(lapis/cmd/nginx.lua::set_base_path) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

552bb93e04f474c1fe0c016b608149dd177ba6ef148d60770d7295ed7dba23a0(lapis/cmd/nginx.lua::set_base_path) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

552bb93e04f474c1fe0c016b608149dd177ba6ef148d60770d7295ed7dba23a0(lapis/cmd/nginx.lua::set_base_path) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

552bb93e04f474c1fe0c016b608149dd177ba6ef148d60770d7295ed7dba23a0(lapis/cmd/nginx.lua::set_base_path) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

ce43de468f392e1cfb7fbacfc728b8de368ecc4854b7909a0f28d7ca816900fe(lapis/cmd/nginx.lua::detach_server) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(lapis/cmd/nginx.lua::check_binary_is_openresty)

ce43de468f392e1cfb7fbacfc728b8de368ecc4854b7909a0f28d7ca816900fe(lapis/cmd/nginx.lua::detach_server) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(lapis/cmd/cqueues.lua::start)

ce43de468f392e1cfb7fbacfc728b8de368ecc4854b7909a0f28d7ca816900fe(lapis/cmd/nginx.lua::detach_server) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(lapis/cmd/nginx.lua::exec)

ce43de468f392e1cfb7fbacfc728b8de368ecc4854b7909a0f28d7ca816900fe(lapis/cmd/nginx.lua::detach_server) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(lapis/cmd/nginx.lua::get_pid)

ce43de468f392e1cfb7fbacfc728b8de368ecc4854b7909a0f28d7ca816900fe(lapis/cmd/nginx.lua::detach_server) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(lapis/cmd/nginx.lua::find_nginx)

ce43de468f392e1cfb7fbacfc728b8de368ecc4854b7909a0f28d7ca816900fe(lapis/cmd/nginx.lua::detach_server) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

ce43de468f392e1cfb7fbacfc728b8de368ecc4854b7909a0f28d7ca816900fe(lapis/cmd/nginx.lua::detach_server) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(lapis/cmd/path.lua::mkdir)

ce43de468f392e1cfb7fbacfc728b8de368ecc4854b7909a0f28d7ca816900fe(lapis/cmd/nginx.lua::detach_server) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(lapis/cmd/path.lua::write_file):::mainFlowStyle

5b05f5c0a3a50fe6e91853351ffcaddcd6b863fe3d2639595e1dcd464dfd4f80(lapis/db/mysql.lua::raw) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new)

5b05f5c0a3a50fe6e91853351ffcaddcd6b863fe3d2639595e1dcd464dfd4f80(lapis/db/mysql.lua::raw) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle

c22c019b5bc887fdab02717d6b8314134416682352d2e2ebf13d445294e65ce5(lapis/db/mysql.lua::luasql) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new)

c22c019b5bc887fdab02717d6b8314134416682352d2e2ebf13d445294e65ce5(lapis/db/mysql.lua::luasql) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(lapis/cmd/actions.lua::execute):::mainFlowStyle


classDef mainFlowStyle color:#000000,fill:#7CB9F4
classDef rootsStyle color:#000000,fill:#00FFF4
classDef Style1 color:#000000,fill:#00FFAA
classDef Style2 color:#000000,fill:#FFFF00
classDef Style3 color:#000000,fill:#AA7CB9

%% Swimm:
%% graph TD;
%%       331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>)
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>)
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>)
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:3:3" line-data="          local attach_server, get_pid">`attach_server`</SwmToken>)
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>)
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::server)
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new)
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="232:3:3" line-data="          local send_signal">`send_signal`</SwmToken>)
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="180:3:3" line-data="          local send_hup">`send_hup`</SwmToken>)
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="213:3:3" line-data="          local send_term">`send_term`</SwmToken>)
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::exec)
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>)
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>)
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>)
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::write):::mainFlowStyle
%% 
%% 331dcc037eec9781d9b9a1dbde93cd54b8aa3f19eead06067635fcc655b773d9(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="68:1:1" line-data="    execute_safe = function(self, args)">`execute_safe`</SwmToken>) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>)
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>)
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>)
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:3:3" line-data="          local attach_server, get_pid">`attach_server`</SwmToken>)
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>)
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::server)
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new)
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="232:3:3" line-data="          local send_signal">`send_signal`</SwmToken>)
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="180:3:3" line-data="          local send_hup">`send_hup`</SwmToken>)
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="213:3:3" line-data="          local send_term">`send_term`</SwmToken>)
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::exec)
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>)
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>)
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>)
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::write):::mainFlowStyle
%% 
%% 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>)
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>)
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>)
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>)
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:3:3" line-data="          local attach_server, get_pid">`attach_server`</SwmToken>)
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>)
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::server)
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new)
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="232:3:3" line-data="          local send_signal">`send_signal`</SwmToken>)
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="180:3:3" line-data="          local send_hup">`send_hup`</SwmToken>)
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="213:3:3" line-data="          local send_term">`send_term`</SwmToken>)
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::exec)
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>)
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>)
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::write):::mainFlowStyle
%% 
%% e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>)
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>)
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>)
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>)
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>)
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:3:3" line-data="          local attach_server, get_pid">`attach_server`</SwmToken>)
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>)
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::server)
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new)
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="232:3:3" line-data="          local send_signal">`send_signal`</SwmToken>)
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="180:3:3" line-data="          local send_hup">`send_hup`</SwmToken>)
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="213:3:3" line-data="          local send_term">`send_term`</SwmToken>)
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::exec)
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>)
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::write):::mainFlowStyle
%% 
%% 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>)
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>)
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>)
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>)
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>)
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:3:3" line-data="          local attach_server, get_pid">`attach_server`</SwmToken>)
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>)
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::server)
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new)
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="232:3:3" line-data="          local send_signal">`send_signal`</SwmToken>)
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="180:3:3" line-data="          local send_hup">`send_hup`</SwmToken>)
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="213:3:3" line-data="          local send_term">`send_term`</SwmToken>)
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::exec)
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>)
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::write):::mainFlowStyle
%% 
%% ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>)
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>)
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>)
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>)
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>)
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>)
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:3:3" line-data="          local attach_server, get_pid">`attach_server`</SwmToken>)
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>)
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::server)
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new)
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="232:3:3" line-data="          local send_signal">`send_signal`</SwmToken>)
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="180:3:3" line-data="          local send_hup">`send_hup`</SwmToken>)
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="213:3:3" line-data="          local send_term">`send_term`</SwmToken>)
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::exec)
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::write):::mainFlowStyle
%% 
%% 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::write):::mainFlowStyle
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>)
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>)
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>)
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>)
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>)
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>)
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:3:3" line-data="          local attach_server, get_pid">`attach_server`</SwmToken>)
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>)
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::server)
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new)
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="232:3:3" line-data="          local send_signal">`send_signal`</SwmToken>)
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="180:3:3" line-data="          local send_hup">`send_hup`</SwmToken>)
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="213:3:3" line-data="          local send_term">`send_term`</SwmToken>)
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::exec)
%% 
%% 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>)
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>)
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>)
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:3:3" line-data="          local attach_server, get_pid">`attach_server`</SwmToken>)
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>)
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::server)
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new)
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="232:3:3" line-data="          local send_signal">`send_signal`</SwmToken>)
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="180:3:3" line-data="          local send_hup">`send_hup`</SwmToken>)
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="213:3:3" line-data="          local send_term">`send_term`</SwmToken>)
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::exec)
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>)
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>)
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>)
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::write):::mainFlowStyle
%% 
%% 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>)
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>)
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>)
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:3:3" line-data="          local attach_server, get_pid">`attach_server`</SwmToken>)
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>)
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::server)
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new)
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="232:3:3" line-data="          local send_signal">`send_signal`</SwmToken>)
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="180:3:3" line-data="          local send_hup">`send_hup`</SwmToken>)
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="213:3:3" line-data="          local send_term">`send_term`</SwmToken>)
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::exec)
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>)
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>)
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>)
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::write):::mainFlowStyle
%% 
%% 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> 0109d8f8089f589d2eb517b2e0cb1edd8764d5cf0da6fbd073a01ce206db773a(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="94:1:1" line-data="    get_server_module = function(self)">`get_server_module`</SwmToken>)
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>)
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> 553e7b44140cc1179c13bb6ad556ab46fb39dcba26821bda07a06ac9110a7f17(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="90:1:1" line-data="    get_server_type = function(self)">`get_server_type`</SwmToken>)
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:3:3" line-data="          local attach_server, get_pid">`attach_server`</SwmToken>)
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>)
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::server)
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new)
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="232:3:3" line-data="          local send_signal">`send_signal`</SwmToken>)
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="180:3:3" line-data="          local send_hup">`send_hup`</SwmToken>)
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="213:3:3" line-data="          local send_term">`send_term`</SwmToken>)
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::exec)
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>)
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> ef0ffac565bf674ca217b19c4358517a99b4dd7105bfc5a29975df3e77cd3c5f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="60:5:5" line-data="        print(self:format_error(&quot;unknown command `&quot; .. tostring(action_name) .. &quot;&#39;&quot;))">`format_error`</SwmToken>)
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> 76758f7cf07b9236dbfbda22eff7e5e3485bb0121633c4de9467fa10187ef0e2(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>):::mainFlowStyle
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> 67749999fa14dc6297dcbecac73f279037dd2331fba029ab2273b5c88df163d5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="65:5:5" line-data="      assert(self:check_context(action.context))">`check_context`</SwmToken>)
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::write):::mainFlowStyle
%% 
%% b4ff0eeaee91ec37c9565212377bc1c4888c60a49f02cd9a68d97e311a84fbb5(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="97:1:1" line-data="    get_server_actions = function(self)">`get_server_actions`</SwmToken>) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty)
%% 
%% 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::start)
%% 
%% 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec)
%% 
%% 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty)
%% 
%% f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::start)
%% 
%% f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec)
%% 
%% f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::start) --> 2b919f1415221c5cd0f34ee8af1e4c76a895ea04f2eef63f3acb660625f412e7(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::start_server)
%% 
%% 2b919f1415221c5cd0f34ee8af1e4c76a895ea04f2eef63f3acb660625f412e7(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::start_server) --> b9c3b86351c459147c52197efed098ee2ec00dee79e0844fd9d05a76e960b416(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::create_server)
%% 
%% 2b919f1415221c5cd0f34ee8af1e4c76a895ea04f2eef63f3acb660625f412e7(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::start_server) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::start)
%% 
%% b9c3b86351c459147c52197efed098ee2ec00dee79e0844fd9d05a76e960b416(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::create_server) --> 37578ab0d229b5e3efad5310fe298cbfbf3a3e0ffd3925782ed72b60d2df7cd7(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::dispatch)
%% 
%% b9c3b86351c459147c52197efed098ee2ec00dee79e0844fd9d05a76e960b416(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::create_server) --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::write):::mainFlowStyle
%% 
%% 37578ab0d229b5e3efad5310fe298cbfbf3a3e0ffd3925782ed72b60d2df7cd7(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::dispatch) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new)
%% 
%% 37578ab0d229b5e3efad5310fe298cbfbf3a3e0ffd3925782ed72b60d2df7cd7(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::dispatch) --> 37578ab0d229b5e3efad5310fe298cbfbf3a3e0ffd3925782ed72b60d2df7cd7(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::dispatch)
%% 
%% 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new) --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>)
%% 
%% 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new) --> 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::start_nginx)
%% 
%% 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new) --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle
%% 
%% 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new) --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>)
%% 
%% 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty)
%% 
%% 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::start)
%% 
%% 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec)
%% 
%% 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::start)
%% 
%% 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec)
%% 
%% 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty)
%% 
%% 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec)
%% 
%% 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::start)
%% 
%% 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty)
%% 
%% 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle --> 4ef81b6269bdd84a42c7f16bc5e524d32fb1b41eedb385b40c122dc6877ff46c(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::write):::mainFlowStyle
%% 
%% 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::start_nginx) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec)
%% 
%% 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::start_nginx) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::start_nginx) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::start)
%% 
%% 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::start_nginx) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty)
%% 
%% 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::start_nginx) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::start_nginx) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::start_nginx) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::start_nginx) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:3:3" line-data="          local attach_server, get_pid">`attach_server`</SwmToken>) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty)
%% 
%% e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:3:3" line-data="          local attach_server, get_pid">`attach_server`</SwmToken>) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::start)
%% 
%% e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:3:3" line-data="          local attach_server, get_pid">`attach_server`</SwmToken>) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec)
%% 
%% e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:3:3" line-data="          local attach_server, get_pid">`attach_server`</SwmToken>) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:3:3" line-data="          local attach_server, get_pid">`attach_server`</SwmToken>) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:3:3" line-data="          local attach_server, get_pid">`attach_server`</SwmToken>) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:3:3" line-data="          local attach_server, get_pid">`attach_server`</SwmToken>) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% e429aa41b4f3880c30c2394eeb64f236d0babc4f652a23356128f11c146e900f(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:3:3" line-data="          local attach_server, get_pid">`attach_server`</SwmToken>) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::server) --> 730838585b8a86dc1316ec78777dc7c4637c9c0f0e985b6175fe2b36692e5df3(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="177:3:3" line-data="          local write_config_for">`write_config_for`</SwmToken>)
%% 
%% 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::server) --> 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::start_nginx)
%% 
%% 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::server) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::server) --> e8c954711b390a27b7b2704819cfe4e3be310bf8ba6313552eed6426e91facd3(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>):::mainFlowStyle
%% 
%% 0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::server) --> 226841ada20e87ae21716ac7be4689a111ee8dd4b3d7496f70f87e256557b38f(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="202:5:5" line-data="            return self:fail_with_message(&quot;failed to find nginx process&quot;)">`fail_with_message`</SwmToken>)
%% 
%% c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="232:3:3" line-data="          local send_signal">`send_signal`</SwmToken>) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="232:3:3" line-data="          local send_signal">`send_signal`</SwmToken>) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec)
%% 
%% c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="232:3:3" line-data="          local send_signal">`send_signal`</SwmToken>) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::start)
%% 
%% c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="232:3:3" line-data="          local send_signal">`send_signal`</SwmToken>) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty)
%% 
%% c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="232:3:3" line-data="          local send_signal">`send_signal`</SwmToken>) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="232:3:3" line-data="          local send_signal">`send_signal`</SwmToken>) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="232:3:3" line-data="          local send_signal">`send_signal`</SwmToken>) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% c8054b45d5acd6417646db28a9911b807865f9cbe2d592be5cfd3290dd56ec99(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="232:3:3" line-data="          local send_signal">`send_signal`</SwmToken>) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="180:3:3" line-data="          local send_hup">`send_hup`</SwmToken>) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="180:3:3" line-data="          local send_hup">`send_hup`</SwmToken>) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec)
%% 
%% 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="180:3:3" line-data="          local send_hup">`send_hup`</SwmToken>) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::start)
%% 
%% 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="180:3:3" line-data="          local send_hup">`send_hup`</SwmToken>) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty)
%% 
%% 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="180:3:3" line-data="          local send_hup">`send_hup`</SwmToken>) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="180:3:3" line-data="          local send_hup">`send_hup`</SwmToken>) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="180:3:3" line-data="          local send_hup">`send_hup`</SwmToken>) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% 6a61e8bd5415fd7f4bd84e81574fb3d17f887bad1d8d19ba30d0c44a661f9ea5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="180:3:3" line-data="          local send_hup">`send_hup`</SwmToken>) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="213:3:3" line-data="          local send_term">`send_term`</SwmToken>) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="213:3:3" line-data="          local send_term">`send_term`</SwmToken>) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec)
%% 
%% 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="213:3:3" line-data="          local send_term">`send_term`</SwmToken>) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::start)
%% 
%% 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="213:3:3" line-data="          local send_term">`send_term`</SwmToken>) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty)
%% 
%% 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="213:3:3" line-data="          local send_term">`send_term`</SwmToken>) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="213:3:3" line-data="          local send_term">`send_term`</SwmToken>) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="213:3:3" line-data="          local send_term">`send_term`</SwmToken>) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% 96fe154c9cd8b81d425aae58e8659691800b83742dca8f2f7a3fd5a11bd53fc6(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="213:3:3" line-data="          local send_term">`send_term`</SwmToken>) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% 5c12723bc0be5a100ded12e6ed0d15f5ce9dbff99c0a46e150e701d423b08081(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::exec) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% 3fa2e17bdcec29ddc5a431b25a00c26f3976cc9311a0aef7c573818c10f429e5(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::__call) --> 2fdfaf69cadccecb1c9300bade929d0f487e1de1c2f0d34999fc7b67467f9f50(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::__init)
%% 
%% 2fdfaf69cadccecb1c9300bade929d0f487e1de1c2f0d34999fc7b67467f9f50(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::__init) --> 552bb93e04f474c1fe0c016b608149dd177ba6ef148d60770d7295ed7dba23a0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::set_base_path)
%% 
%% 552bb93e04f474c1fe0c016b608149dd177ba6ef148d60770d7295ed7dba23a0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::set_base_path) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec)
%% 
%% 552bb93e04f474c1fe0c016b608149dd177ba6ef148d60770d7295ed7dba23a0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::set_base_path) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% 552bb93e04f474c1fe0c016b608149dd177ba6ef148d60770d7295ed7dba23a0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::set_base_path) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::start)
%% 
%% 552bb93e04f474c1fe0c016b608149dd177ba6ef148d60770d7295ed7dba23a0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::set_base_path) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty)
%% 
%% 552bb93e04f474c1fe0c016b608149dd177ba6ef148d60770d7295ed7dba23a0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::set_base_path) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% 552bb93e04f474c1fe0c016b608149dd177ba6ef148d60770d7295ed7dba23a0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::set_base_path) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% 552bb93e04f474c1fe0c016b608149dd177ba6ef148d60770d7295ed7dba23a0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::set_base_path) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% 552bb93e04f474c1fe0c016b608149dd177ba6ef148d60770d7295ed7dba23a0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::set_base_path) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% ce43de468f392e1cfb7fbacfc728b8de368ecc4854b7909a0f28d7ca816900fe(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::detach_server) --> f2bd37b666b50c6484b49f78d9ea33f3a7ca1119a173902e32a6b8afc17ad0e7(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::check_binary_is_openresty)
%% 
%% ce43de468f392e1cfb7fbacfc728b8de368ecc4854b7909a0f28d7ca816900fe(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::detach_server) --> 0ecaf63977085e6b6076fd2d9d3c164e90bf73f2e6cebb719d4eebf602101f23(<SwmPath>[lapis/cmd/cqueues.lua](lapis/cmd/cqueues.lua)</SwmPath>::start)
%% 
%% ce43de468f392e1cfb7fbacfc728b8de368ecc4854b7909a0f28d7ca816900fe(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::detach_server) --> 76e40869d413e77ef9a3e454bc4b3287b02a2108db6da4fd7a9b5cc321dd4a32(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::exec)
%% 
%% ce43de468f392e1cfb7fbacfc728b8de368ecc4854b7909a0f28d7ca816900fe(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::detach_server) --> 4147351251feeb8f05efc341f1215305a3c6200b2b27ea39d6f6c3dce06f26d0(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="256:6:6" line-data="          local attach_server, get_pid">`get_pid`</SwmToken>)
%% 
%% ce43de468f392e1cfb7fbacfc728b8de368ecc4854b7909a0f28d7ca816900fe(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::detach_server) --> 87d4989cfb1599497d6f4aa525f25c842d1890ddef42c41f5270f61725011ece(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="325:3:3" line-data="          local find_nginx">`find_nginx`</SwmToken>)
%% 
%% ce43de468f392e1cfb7fbacfc728b8de368ecc4854b7909a0f28d7ca816900fe(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::detach_server) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% ce43de468f392e1cfb7fbacfc728b8de368ecc4854b7909a0f28d7ca816900fe(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::detach_server) --> 68b198af8c74f29b90125d551d5efaad5ff7b3daf1ff84557c56c11ac77b6767(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::mkdir)
%% 
%% ce43de468f392e1cfb7fbacfc728b8de368ecc4854b7909a0f28d7ca816900fe(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::detach_server) --> e0dd7c16a3154943c0e408dcb44952a01daddf75de5408669021ac165335620e(<SwmPath>[lapis/cmd/path.lua](lapis/cmd/path.lua)</SwmPath>::<SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken>):::mainFlowStyle
%% 
%% 5b05f5c0a3a50fe6e91853351ffcaddcd6b863fe3d2639595e1dcd464dfd4f80(<SwmPath>[lapis/db/mysql.lua](lapis/db/mysql.lua)</SwmPath>::raw) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new)
%% 
%% 5b05f5c0a3a50fe6e91853351ffcaddcd6b863fe3d2639595e1dcd464dfd4f80(<SwmPath>[lapis/db/mysql.lua](lapis/db/mysql.lua)</SwmPath>::raw) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% c22c019b5bc887fdab02717d6b8314134416682352d2e2ebf13d445294e65ce5(<SwmPath>[lapis/db/mysql.lua](lapis/db/mysql.lua)</SwmPath>::luasql) --> 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new)
%% 
%% c22c019b5bc887fdab02717d6b8314134416682352d2e2ebf13d445294e65ce5(<SwmPath>[lapis/db/mysql.lua](lapis/db/mysql.lua)</SwmPath>::luasql) --> 04a215b81f0da4f0e2055cf2f69408596ab4d230ba9290806126ade918825fbb(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::execute):::mainFlowStyle
%% 
%% 
%% classDef mainFlowStyle color:#000000,fill:#7CB9F4
%% classDef rootsStyle color:#000000,fill:#00FFF4
%% classDef Style1 color:#000000,fill:#00FFAA
%% classDef Style2 color:#000000,fill:#FFFF00
%% classDef Style3 color:#000000,fill:#AA7CB9
```

# Starting the file writing process

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start write operation"] --> node2["Perform safe file write"]
    node2 --> node3{"Was write successful?"}
    node3 -->|"Yes"| node4["Return success"]
    node3 -->|"No"| node5["Raise error"]
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section initiates the file writing process by safely writing data to a file, ensuring the file system state is appropriate before writing.

| Category       | Rule Name            | Description                                                                          |
| -------------- | -------------------- | ------------------------------------------------------------------------------------ |
| Business logic | Success confirmation | If the write operation is successful, the system must return a success confirmation. |

<SwmSnippet path="/lapis/cmd/actions.lua" line="303">

---

The <SwmToken path="lapis/cmd/actions.lua" pos="303:1:1" line-data="            write = function(_, ...)">`write`</SwmToken> function kicks off writing by safely delegating to <SwmToken path="lapis/cmd/actions.lua" pos="304:7:7" line-data="              return assert(self:write_file_safe(...))">`write_file_safe`</SwmToken>, which handles file existence checks and directory creation.

```lua
            write = function(_, ...)
              return assert(self:write_file_safe(...))
            end,
            mod_to_path = function(self, mod)
              return mod:gsub("%.", "/")
            end
          }
```

---

</SwmSnippet>

# Ensuring safe file creation and directory setup

This section ensures safe file creation and directory setup by preventing overwriting existing files, creating necessary directories, and writing content to files securely. It also manages the execution flow by retrieving and running the requested actions.

| Category        | Rule Name                | Description                                                                                                            |
| --------------- | ------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| Data validation | Prevent file overwrite   | Prevent overwriting existing files by checking if the target file already exists before writing.                       |
| Data validation | Require file content     | Require that file content is provided and not empty before writing to avoid creating empty files.                      |
| Business logic  | Ensure directory exists  | Create the directory path if it does not exist before writing the file to ensure the file can be created successfully. |
| Business logic  | Execute requested action | After successful file creation, retrieve and execute the requested action command to continue the workflow.            |

<SwmSnippet path="/lapis/cmd/actions.lua" line="19">

---

In <SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>, it first checks if the file exists to prevent overwriting. If the directory path doesn't exist, it creates it. Then it calls the path module's <SwmToken path="lapis/cmd/actions.lua" pos="32:5:5" line-data="      self.path.write_file(file, content)">`write_file`</SwmToken> to actually write the content to disk.

```lua
    write_file_safe = function(self, file, content)
      colors = require("ansicolors")
      if self.path.exists(file) then
        return nil, "file already exists: " .. tostring(file)
      end
      do
        local prefix = file:match("^(.+)/[^/]+$")
        if prefix then
          if not (self.path.exists(prefix)) then
            self.path.mkdir(prefix)
          end
        end
      end
      self.path.write_file(file, content)
      return true
    end,
    execute = function(self, args)
      do
        local _tbl_0 = { }
        for i, a in pairs(args) do
          if type(i) == "number" and i > 0 then
            _tbl_0[i] = a
          end
        end
        args = _tbl_0
      end
      local flags, plain_args = parse_flags(args)
      local action_name = plain_args[1] or self.defalt_action
      local action = self:get_action(action_name)
      local rest
      do
        local _accum_0 = { }
        local _len_0 = 1
        for _index_0 = 2, #plain_args do
          local arg = plain_args[_index_0]
          _accum_0[_len_0] = arg
          _len_0 = _len_0 + 1
        end
        rest = _accum_0
      end
      if not (action) then
        print(self:format_error("unknown command `" .. tostring(action_name) .. "'"))
```

---

</SwmSnippet>

<SwmSnippet path="/lapis/cmd/path.lua" line="29">

---

<SwmToken path="lapis/cmd/path.lua" pos="29:0:0" line-data="write_file = function(path, content)">`write_file`</SwmToken> opens the given path for writing, writes the content, then closes the file. It asserts content is provided to avoid empty writes.

```lua
write_file = function(path, content)
  assert(content, "trying to write file with no content")
  do
    local _with_0 = io.open(path, "w")
    _with_0:write(content)
    _with_0:close()
    return _with_0
  end
end
```

---

</SwmSnippet>

<SwmSnippet path="/lapis/cmd/actions.lua" line="61">

---

After returning from the file writing in <SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken>, the flow moves to get the requested action using <SwmToken path="lapis/cmd/actions.lua" pos="61:3:3" line-data="        self:get_action(&quot;help&quot;)[1](self, unpack(rest))">`get_action`</SwmToken>. This lets the system know what command to run next.

```lua
        self:get_action("help")[1](self, unpack(rest))
        return 
      end
      local fn = assert(action[1], "action `" .. tostring(action_name) .. "' not implemented")
      assert(self:check_context(action.context))
      return fn(self, flags, unpack(rest))
    end,
    execute_safe = function(self, args)
      local trace = false
      for _index_0 = 1, #args do
        local v = args[_index_0]
        if v == "--trace" then
          trace = true
        end
      end
      if trace then
        return self:execute(args)
      end
```

---

</SwmSnippet>

## Resolving commands to actions

This section handles resolving commands to actions within the Lualapis command-line interface, including setting up the environment context, running migrations, and executing command-specific logic such as generating files from templates.

| Category        | Rule Name                          | Description                                                                                                                                                                                                                                       |
| --------------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Data validation | Command resolution                 | Commands must be resolved to specific actions that are defined and recognized by the system to ensure valid execution.                                                                                                                            |
| Data validation | Template validation                | If a command involves generating files from templates, the template module must be a valid table and include a write function to perform the generation.                                                                                          |
| Data validation | Argument validation for generation | If the template module provides a <SwmToken path="lapis/cmd/actions.lua" pos="310:5:5" line-data="          if tpl.check_args then">`check_args`</SwmToken> function, it must be called to validate the arguments passed to the generate command. |
| Business logic  | Help command availability          | The system must support a help command that displays usage information and available commands to assist users.                                                                                                                                    |

<SwmSnippet path="/lapis/cmd/actions.lua" line="32">

---

In <SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>, it requires the environment module to set up context for actions

```lua
          local env = require("lapis.environment")
```

---

</SwmSnippet>

<SwmSnippet path="/lapis/cmd/actions.lua" line="33">

---

After returning from loading environment and migrations, the flow calls <SwmToken path="lapis/cmd/actions.lua" pos="35:1:1" line-data="    execute = function(self, args)">`execute`</SwmToken> to run the command fetched by <SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>.

```lua
          env.push(environment, {
            show_queries = true
          })
          local migrations = require("lapis.db.migrations")
          migrations.run_migrations(require("migrations"))
          return env.pop()
        end
      },
      {
        name = "generate",
        usage = "generate <template> [args...]",
        help = "generates a new file from template",
        function(self, flags, template_name, ...)
          local tpl, module_name
          pcall(function()
            module_name = "generators." .. tostring(template_name)
            tpl = require(module_name)
          end)
          if not (tpl) then
            tpl = require("lapis.cmd.templates." .. tostring(template_name))
          end
          if not (type(tpl) == "table") then
            error("invalid generator `" .. tostring(module_name or template_name) .. "`, module must be table")
          end
          local writer = {
            write = function(_, ...)
              return assert(self:write_file_safe(...))
            end,
            mod_to_path = function(self, mod)
              return mod:gsub("%.", "/")
            end
          }
          if tpl.check_args then
            tpl.check_args(...)
          end
          if not (type(tpl.write) == "function") then
            error("generator `" .. tostring(module_name or template_name) .. "` is missing write function")
          end
          return tpl.write(writer, ...)
        end
      },
      {
        name = "help",
        help = "show this text",
        function(self)
          print(colors("Lapis " .. tostring(require("lapis.version"))))
          print("usage: lapis <action> [arguments]")
          local find_nginx
```

---

</SwmSnippet>

### Running the selected command

This section handles running the selected command by cleaning up arguments, parsing flags, validating the action and context, and then executing the action function with the provided flags and arguments.

| Category        | Rule Name          | Description                                                                                                                            |
| --------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| Data validation | Action validation  | The selected action must exist and be valid before execution to prevent runtime errors.                                                |
| Data validation | Context validation | The context in which the action runs must be valid and appropriate for the action to execute correctly.                                |
| Business logic  | Action execution   | After validation, the action function is called with the parsed flags and cleaned arguments to perform the intended command operation. |

<SwmSnippet path="/lapis/cmd/actions.lua" line="32">

---

In <SwmToken path="lapis/cmd/actions.lua" pos="35:1:1" line-data="    execute = function(self, args)">`execute`</SwmToken>, it cleans up the arguments, parses flags, and identifies which action to run next.

```lua
      }
```

---

</SwmSnippet>

<SwmSnippet path="/lapis/cmd/actions.lua" line="33">

---

After <SwmToken path="lapis/cmd/actions.lua" pos="303:1:1" line-data="            write = function(_, ...)">`write`</SwmToken> returns, <SwmToken path="lapis/cmd/actions.lua" pos="35:1:1" line-data="    execute = function(self, args)">`execute`</SwmToken> asserts the action exists and context is valid, then calls the action function with flags and arguments.

```lua
    }
  }
```

---

</SwmSnippet>

### Listing and describing available commands

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start get_action"]
    node1 --> node2{"Is nginx found?"}
    node2 -->|"Yes"| node3["Print nginx usage message"]
    node2 -->|"No"| node4["Print nginx not found message"]
    node3 --> node5["Print default environment"]
    node4 --> node5
    node5 --> node6["Print header #quot;Available actions:#quot;"]
    node6 --> node7["Initialize visible actions list"]
    node7 --> loop1
    subgraph loop1["For each action in actions"]
        node8{"Is action hidden?"}
        node8 -->|"No"| node9["Add action usage and help to visible list"]
        node8 -->|"Yes"| node8
        node9 --> node8
    end
    loop1 --> node10["Print formatted visible actions list"]
    node10 --> node11["End get_action"]
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start <SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>"]
%%     node1 --> node2{"Is nginx found?"}
%%     node2 -->|"Yes"| node3["Print nginx usage message"]
%%     node2 -->|"No"| node4["Print nginx not found message"]
%%     node3 --> node5["Print default environment"]
%%     node4 --> node5
%%     node5 --> node6["Print header #quot;Available actions:#quot;"]
%%     node6 --> node7["Initialize visible actions list"]
%%     node7 --> loop1
%%     subgraph loop1["For each action in actions"]
%%         node8{"Is action hidden?"}
%%         node8 -->|"No"| node9["Add action usage and help to visible list"]
%%         node8 -->|"Yes"| node8
%%         node9 --> node8
%%     end
%%     loop1 --> node10["Print formatted visible actions list"]
%%     node10 --> node11["End <SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken>"]
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/lapis/cmd/actions.lua" line="81">

---

After returning from <SwmToken path="lapis/cmd/actions.lua" pos="303:1:1" line-data="            write = function(_, ...)">`write`</SwmToken>, the <SwmToken path="lapis/cmd/actions.lua" pos="47:9:9" line-data="      local action = self:get_action(action_name)">`get_action`</SwmToken> help command prints version, environment, and lists all commands with usage and help info.

```lua
          find_nginx = require("lapis.cmd.nginx").find_nginx
          local nginx = find_nginx()
          if nginx then
            print("using nginx: " .. tostring(nginx))
          else
            print("can not find suitable server installation")
          end
          print("default environment: " .. tostring(default_environment()))
          print()
          print("Available actions:")
          print()
          print(columnize((function()
            local _accum_0 = { }
            local _len_0 = 1
            local _list_0 = self.actions
            for _index_0 = 1, #_list_0 do
              local t = _list_0[_index_0]
              if not t.hidden then
                _accum_0[_len_0] = {
                  t.usage or t.name,
                  t.help
                }
                _len_0 = _len_0 + 1
              end
            end
            return _accum_0
          end)()))
          return print()
        end
      }
    }
  }
```

---

</SwmSnippet>

## Coordinating command execution and error handling

<SwmSnippet path="/lapis/cmd/actions.lua" line="79">

---

After returning from <SwmToken path="lapis/cmd/actions.lua" pos="113:1:1" line-data="    get_action = function(self, name)">`get_action`</SwmToken>, <SwmToken path="lapis/cmd/actions.lua" pos="138:3:3" line-data="            self:write_file_safe(&quot;app.lua&quot;, require(&quot;lapis.cmd.templates.app_lua&quot;))">`write_file_safe`</SwmToken> wraps <SwmToken path="lapis/cmd/actions.lua" pos="80:5:5" line-data="        return self:execute(args)">`execute`</SwmToken> in <SwmToken path="lapis/cmd/actions.lua" pos="79:3:3" line-data="      return xpcall(function()">`xpcall`</SwmToken> to catch errors, print messages, and exit cleanly if something goes wrong.

```lua
      return xpcall(function()
        return self:execute(args)
      end, function(err)
        err = err:match("^.-:.-:.(.*)$") or err
        local msg = colors("%{bright red}Error:%{reset} " .. tostring(err))
        print(msg)
        print(" * Run with --trace to see traceback")
        print(" * Report issues to https://github.com/leafo/lapis/issues")
        return os.exit(1)
      end)
    end,
    get_server_type = function(self)
      local config = require("lapis.config").get()
      return config.server
    end,
    get_server_module = function(self)
      return require("lapis.cmd." .. tostring(self:get_server_type()))
    end,
    get_server_actions = function(self)
      return require("lapis.cmd." .. tostring(self:get_server_type()) .. ".actions")
    end,
    check_context = function(self, contexts)
      if not (contexts) then
        return true
      end
      local s = self:get_server_module()
      for _index_0 = 1, #contexts do
        local c = contexts[_index_0]
        if c == s.type then
          return true
        end
      end
      return nil, "command not available for selected server (using " .. tostring(s.type) .. ", needs " .. tostring(table.concat(contexts, ", ")) .. ")"
    end,
    get_action = function(self, name)
      for k, v in ipairs(self.actions) do
        if v.name == name then
          return v
        end
      end
      local action
      pcall(function()
        action = require("lapis.cmd.actions." .. tostring(name))
      end)
      return action
    end,
    actions = {
      {
        name = "new",
        help = "create a new lapis project in the current directory",
        function(self, flags)
          local server_actions
          if flags.cqueues then
            server_actions = require("lapis.cmd.cqueues.actions")
          else
            server_actions = require("lapis.cmd.nginx.actions")
          end
          server_actions.new(self, flags)
          if flags.lua then
            self:write_file_safe("app.lua", require("lapis.cmd.templates.app_lua"))
            self:write_file_safe("models.lua", require("lapis.cmd.templates.models_lua"))
          else
            self:write_file_safe("app.moon", require("lapis.cmd.templates.app"))
            self:write_file_safe("models.moon", require("lapis.cmd.templates.models"))
          end
          if flags.git then
            self:write_file_safe(".gitignore", require("lapis.cmd.templates.gitignore")(flags))
          end
          if flags.tup then
            local tup_files = require("lapis.cmd.templates.tup")
            for fname, content in pairs(tup_files) do
              self:write_file_safe(fname, content)
            end
          end
        end
      },
      {
        name = "server",
        usage = "server [environment]",
        help = "build config and start server",
        function(self, flags, environment)
          if environment == nil then
            environment = default_environment()
          end
          return self:get_server_actions().server(self, flags, environment)
        end
      },
      {
        name = "build",
        usage = "build [environment]",
        help = "build config, send HUP if server running",
        context = {
          "nginx"
        },
        function(self, flags, environment)
          if environment == nil then
            environment = default_environment()
          end
          local write_config_for
          write_config_for = require("lapis.cmd.nginx").write_config_for
          write_config_for(environment)
          local send_hup
          send_hup = require("lapis.cmd.nginx").send_hup
          local pid = send_hup()
          if pid then
            return print(colors("%{green}HUP " .. tostring(pid)))
          end
        end
      },
      {
        name = "hup",
        hidden = true,
        help = "send HUP signal to running server",
        context = {
          "nginx"
        },
        function(self)
          local send_hup
          send_hup = require("lapis.cmd.nginx").send_hup
          local pid = send_hup()
          if pid then
            return print(colors("%{green}HUP " .. tostring(pid)))
          else
            return self:fail_with_message("failed to find nginx process")
          end
        end
      },
      {
        name = "term",
        help = "sends TERM signal to shut down a running server",
        context = {
          "nginx"
        },
        function(self)
          local send_term
          send_term = require("lapis.cmd.nginx").send_term
          local pid = send_term()
          if pid then
            return print(colors("%{green}TERM " .. tostring(pid)))
          else
            return self:fail_with_message("failed to find nginx process")
          end
        end
      },
      {
        name = "signal",
        hidden = true,
        help = "send arbitrary signal to running server",
        context = {
          "nginx"
        },
        function(self, flags, signal)
          assert(signal, "Missing signal")
          local send_signal
          send_signal = require("lapis.cmd.nginx").send_signal
          local pid = send_signal(signal)
          if pid then
            return print(colors("%{green}Sent " .. tostring(signal) .. " to " .. tostring(pid)))
          else
            return self:fail_with_message("failed to find nginx process")
          end
        end
      },
      {
        name = "exec",
        usage = "exec <lua-string>",
        help = "execute Lua on the server",
        context = {
          "nginx"
        },
        function(self, flags, code, environment)
          if environment == nil then
            environment = default_environment()
          end
          if not (code) then
            self:fail_with_message("missing lua-string: exec <lua-string>")
          end
          local attach_server, get_pid
          do
            local _obj_0 = require("lapis.cmd.nginx")
            attach_server, get_pid = _obj_0.attach_server, _obj_0.get_pid
          end
          if not (get_pid()) then
            print(colors("%{green}Using temporary server..."))
          end
          local server = attach_server(environment)
          print(server:exec(code))
          return server:detach()
        end
      },
      {
        name = "migrate",
        usage = "migrate [environment]",
        help = "run migrations",
        function(self, flags, environment)
          if environment == nil then
            environment = default_environment()
          end
          local env = require("lapis.environment")
          env.push(environment, {
            show_queries = true
          })
          local migrations = require("lapis.db.migrations")
          migrations.run_migrations(require("migrations"))
          return env.pop()
        end
      },
      {
        name = "generate",
        usage = "generate <template> [args...]",
        help = "generates a new file from template",
        function(self, flags, template_name, ...)
          local tpl, module_name
          pcall(function()
            module_name = "generators." .. tostring(template_name)
            tpl = require(module_name)
          end)
          if not (tpl) then
            tpl = require("lapis.cmd.templates." .. tostring(template_name))
          end
          if not (type(tpl) == "table") then
            error("invalid generator `" .. tostring(module_name or template_name) .. "`, module must be table")
          end
          local writer = {
            write = function(_, ...)
              return assert(self:write_file_safe(...))
            end,
            mod_to_path = function(self, mod)
              return mod:gsub("%.", "/")
            end
          }
          if tpl.check_args then
            tpl.check_args(...)
          end
          if not (type(tpl.write) == "function") then
            error("generator `" .. tostring(module_name or template_name) .. "` is missing write function")
          end
```

---

</SwmSnippet>

<SwmSnippet path="/lapis/cmd/actions.lua" line="316">

---

After <SwmToken path="lapis/cmd/actions.lua" pos="35:1:1" line-data="    execute = function(self, args)">`execute`</SwmToken> returns, the flow goes back to the generator's <SwmToken path="lapis/cmd/actions.lua" pos="316:5:5" line-data="          return tpl.write(writer, ...)">`write`</SwmToken> function, which calls <SwmToken path="lapis/cmd/actions.lua" pos="19:1:1" line-data="    write_file_safe = function(self, file, content)">`write_file_safe`</SwmToken> to write the file safely.

```lua
          return tpl.write(writer, ...)
        end
      },
      {
        name = "help",
        help = "show this text",
        function(self)
          print(colors("Lapis " .. tostring(require("lapis.version"))))
          print("usage: lapis <action> [arguments]")
          local find_nginx
          find_nginx = require("lapis.cmd.nginx").find_nginx
          local nginx = find_nginx()
          if nginx then
            print("using nginx: " .. tostring(nginx))
          else
            print("can not find suitable server installation")
          end
          print("default environment: " .. tostring(default_environment()))
          print()
          print("Available actions:")
          print()
          print(columnize((function()
            local _accum_0 = { }
            local _len_0 = 1
            local _list_0 = self.actions
            for _index_0 = 1, #_list_0 do
              local t = _list_0[_index_0]
              if not t.hidden then
                _accum_0[_len_0] = {
                  t.usage or t.name,
                  t.help
                }
                _len_0 = _len_0 + 1
              end
            end
            return _accum_0
          end)()))
          return print()
        end
      }
    }
  }
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTHVhbGFwaXMlM0ElM0FHb3BpbmF0aHJlZGR5NjY=" repo-name="Lualapis"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
