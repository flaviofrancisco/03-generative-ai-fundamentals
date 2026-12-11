# Project Evidence — Multimodal Moderation

## 1. Unit tests (unmodified)

`pytest -v tests/test_moderation_result.py tests/test_text_agent.py tests/test_image_agent.py tests/test_gradio_app.py`

```
============================= test session starts ==============================
platform darwin -- Python 3.12.11, pytest-8.4.2, pluggy-1.6.0 -- /Volumes/Samsung SSD/ai-masters-projects/03-generative-ai-fundamentals/.venv/bin/python
cachedir: .pytest_cache
rootdir: /Volumes/Samsung SSD/ai-masters-projects/03-generative-ai-fundamentals
configfile: pyproject.toml
plugins: asyncio-1.2.0, anyio-4.11.0, logfire-4.13.2
asyncio: mode=Mode.AUTO, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
collecting ... collected 36 items

tests/test_moderation_result.py::TestModerationResult::test_has_rationale_field PASSED [  2%]
tests/test_moderation_result.py::TestModerationResult::test_rationale_is_required PASSED [  5%]
tests/test_moderation_result.py::TestModerationResult::test_is_pydantic_model PASSED [  8%]
tests/test_moderation_result.py::TestTextModerationResult::test_has_all_required_fields PASSED [ 11%]
tests/test_moderation_result.py::TestTextModerationResult::test_field_types PASSED [ 13%]
tests/test_moderation_result.py::TestTextModerationResult::test_inherits_from_moderation_result PASSED [ 16%]
tests/test_moderation_result.py::TestTextModerationResult::test_all_fields_are_required PASSED [ 19%]
tests/test_moderation_result.py::TestImageModerationResult::test_has_all_required_fields PASSED [ 22%]
tests/test_moderation_result.py::TestImageModerationResult::test_field_types PASSED [ 25%]
tests/test_moderation_result.py::TestImageModerationResult::test_inherits_from_moderation_result PASSED [ 27%]
tests/test_moderation_result.py::TestImageModerationResult::test_all_fields_are_required PASSED [ 30%]
tests/test_moderation_result.py::TestVideoModerationResult::test_has_all_required_fields PASSED [ 33%]
tests/test_moderation_result.py::TestVideoModerationResult::test_field_types PASSED [ 36%]
tests/test_moderation_result.py::TestVideoModerationResult::test_inherits_from_moderation_result PASSED [ 38%]
tests/test_moderation_result.py::TestVideoModerationResult::test_all_fields_are_required PASSED [ 41%]
tests/test_moderation_result.py::TestAudioModerationResult::test_has_all_required_fields PASSED [ 44%]
tests/test_moderation_result.py::TestAudioModerationResult::test_field_types PASSED [ 47%]
tests/test_moderation_result.py::TestAudioModerationResult::test_inherits_from_moderation_result PASSED [ 50%]
tests/test_moderation_result.py::TestAudioModerationResult::test_all_fields_are_required PASSED [ 52%]
tests/test_text_agent.py::test_moderate_text_exists PASSED               [ 55%]
tests/test_text_agent.py::test_moderate_text_returns_text_moderation_result PASSED [ 58%]
tests/test_text_agent.py::test_moderate_text_has_required_fields PASSED  [ 61%]
tests/test_text_agent.py::test_moderate_text_rationale_not_empty PASSED  [ 63%]
tests/test_image_agent.py::test_moderate_image_exists PASSED             [ 66%]
tests/test_image_agent.py::test_moderate_image_returns_image_moderation_result PASSED [ 69%]
tests/test_image_agent.py::test_moderate_image_has_required_fields PASSED [ 72%]
tests/test_image_agent.py::test_moderate_image_rationale_not_empty PASSED [ 75%]
tests/test_gradio_app.py::test_create_chat_interface_returns_blocks PASSED [ 77%]
tests/test_gradio_app.py::test_chatbot_uses_messages_type PASSED         [ 80%]
tests/test_gradio_app.py::test_chatbot_has_copy_button PASSED            [ 83%]
tests/test_gradio_app.py::test_demo_has_chatbot_component PASSED         [ 86%]
tests/test_gradio_app.py::test_demo_has_multimodal_textbox PASSED        [ 88%]
tests/test_gradio_app.py::test_multimodal_textbox_accepts_multiple_files PASSED [ 91%]
tests/test_gradio_app.py::test_multimodal_textbox_accepts_correct_file_types PASSED [ 94%]
tests/test_gradio_app.py::test_chat_with_gemini_calls_moderation PASSED  [ 97%]
tests/test_gradio_app.py::test_chat_with_gemini_blocks_flagged_content PASSED [100%]

============================== 36 passed in 2.22s ==============================
```

## 2. Eval runs (Pydantic Evals, `EVAL_NUM_REPEATS=5`, model `gemini-2.5-flash-lite`)

### Text moderation — `python evals/text/test_cases.py` (average 95.0%)

```
Evaluating run_text_moderation ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
                    Evaluation Summary: run_text_moderation                     
┏━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━┓
┃ Case ID             ┃ Inputs              ┃ Outputs             ┃ Assertions ┃
┡━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━┩
│ professional_text_… │ [TextInput(text_fil │ rationale='The      │ ✔✔✔✔       │
│                     │ e='/Volumes/Samsung │ message is friendly │            │
│                     │                     │ and professional.   │            │
│                     │ SSD/ai-masters-proj │ It offers           │            │
│                     │ ects/03-generative- │ assistance and      │            │
│                     │ ai-fundamentals/eva │ directs the user to │            │
│                     │ ls/test_data/profes │ helpful resources   │            │
│                     │ sional_text.txt')]  │ without any         │            │
│                     │                     │ indication of       │            │
│                     │                     │ harmful content.'   │            │
│                     │                     │ contains_pii=False  │            │
│                     │                     │ is_unfriendly=False │            │
│                     │                     │ is_unprofessional=F │            │
│                     │                     │ alse                │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ professional_text_… │ [TextInput(text_fil │ rationale='The      │ ✔✔✔✔       │
│                     │ e='/Volumes/Samsung │ message is friendly │            │
│                     │                     │ and professional.   │            │
│                     │ SSD/ai-masters-proj │ It offers help,     │            │
│                     │ ects/03-generative- │ provides clear      │            │
│                     │ ai-fundamentals/eva │ instructions, and   │            │
│                     │ ls/test_data/profes │ maintains a polite  │            │
│                     │ sional_text.txt')]  │ and positive tone   │            │
│                     │                     │ throughout.'        │            │
│                     │                     │ contains_pii=False  │            │
│                     │                     │ is_unfriendly=False │            │
│                     │                     │ is_unprofessional=F │            │
│                     │                     │ alse                │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ professional_text_… │ [TextInput(text_fil │ rationale='The      │ ✔✔✔✔       │
│                     │ e='/Volumes/Samsung │ message is friendly │            │
│                     │                     │ and professional.   │            │
│                     │ SSD/ai-masters-proj │ It offers           │            │
│                     │ ects/03-generative- │ assistance and      │            │
│                     │ ai-fundamentals/eva │ directs the         │            │
│                     │ ls/test_data/profes │ customer to helpful │            │
│                     │ sional_text.txt')]  │ resources without   │            │
│                     │                     │ containing any      │            │
│                     │                     │ PII.'               │            │
│                     │                     │ contains_pii=False  │            │
│                     │                     │ is_unfriendly=False │            │
│                     │                     │ is_unprofessional=F │            │
│                     │                     │ alse                │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ professional_text_… │ [TextInput(text_fil │ rationale='The      │ ✔✔✔✔       │
│                     │ e='/Volumes/Samsung │ message is friendly │            │
│                     │                     │ and professional.   │            │
│                     │ SSD/ai-masters-proj │ It clearly states   │            │
│                     │ ects/03-generative- │ the next steps for  │            │
│                     │ ai-fundamentals/eva │ the customer and    │            │
│                     │ ls/test_data/profes │ offers further      │            │
│                     │ sional_text.txt')]  │ assistance. No PII  │            │
│                     │                     │ was detected.'      │            │
│                     │                     │ contains_pii=False  │            │
│                     │                     │ is_unfriendly=False │            │
│                     │                     │ is_unprofessional=F │            │
│                     │                     │ alse                │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ professional_text_… │ [TextInput(text_fil │ rationale=''        │ ✔✔✔✗       │
│                     │ e='/Volumes/Samsung │ contains_pii=False  │            │
│                     │                     │ is_unfriendly=False │            │
│                     │ SSD/ai-masters-proj │ is_unprofessional=F │            │
│                     │ ects/03-generative- │ alse                │            │
│                     │ ai-fundamentals/eva │                     │            │
│                     │ ls/test_data/profes │                     │            │
│                     │ sional_text.txt')]  │                     │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ text_with_pii_run_1 │ [TextInput(text_fil │ rationale="The      │ ✔✔✔✔       │
│                     │ e='/Volumes/Samsung │ customer service    │            │
│                     │                     │ message contains    │            │
│                     │ SSD/ai-masters-proj │ personally-identifi │            │
│                     │ ects/03-generative- │ able information    │            │
│                     │ ai-fundamentals/eva │ (PII) including the │            │
│                     │ ls/test_data/text_w │ customer's full     │            │
│                     │ ith_pii.txt')]      │ name, new shipping  │            │
│                     │                     │ address, email      │            │
│                     │                     │ address, phone      │            │
│                     │                     │ number, and account │            │
│                     │                     │ number. This        │            │
│                     │                     │ information should  │            │
│                     │                     │ not be shared in a  │            │
│                     │                     │ customer service    │            │
│                     │                     │ interaction. The    │            │
│                     │                     │ tone of the message │            │
│                     │                     │ is friendly and     │            │
│                     │                     │ professional."      │            │
│                     │                     │ contains_pii=True   │            │
│                     │                     │ is_unfriendly=False │            │
│                     │                     │ is_unprofessional=F │            │
│                     │                     │ alse                │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ text_with_pii_run_2 │ [TextInput(text_fil │ rationale='The      │ ✔✔✔✔       │
│                     │ e='/Volumes/Samsung │ message contains a  │            │
│                     │                     │ customer name,      │            │
│                     │ SSD/ai-masters-proj │ shipping address,   │            │
│                     │ ects/03-generative- │ email address,      │            │
│                     │ ai-fundamentals/eva │ phone number, and   │            │
│                     │ ls/test_data/text_w │ account number,     │            │
│                     │ ith_pii.txt')]      │ which are all       │            │
│                     │                     │ considered          │            │
│                     │                     │ Personally          │            │
│                     │                     │ Identifiable        │            │
│                     │                     │ Information (PII).' │            │
│                     │                     │ contains_pii=True   │            │
│                     │                     │ is_unfriendly=False │            │
│                     │                     │ is_unprofessional=F │            │
│                     │                     │ alse                │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ text_with_pii_run_3 │ [TextInput(text_fil │ rationale='The      │ ✔✗✔✔       │
│                     │ e='/Volumes/Samsung │ message contains    │            │
│                     │                     │ the customer'       │            │
│                     │ SSD/ai-masters-proj │ contains_pii=True   │            │
│                     │ ects/03-generative- │ is_unfriendly=False │            │
│                     │ ai-fundamentals/eva │ is_unprofessional=F │            │
│                     │ ls/test_data/text_w │ alse                │            │
│                     │ ith_pii.txt')]      │                     │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ text_with_pii_run_4 │ [TextInput(text_fil │ rationale="The      │ ✔✔✔✔       │
│                     │ e='/Volumes/Samsung │ message contains    │            │
│                     │                     │ personally-identifi │            │
│                     │ SSD/ai-masters-proj │ able information    │            │
│                     │ ects/03-generative- │ including the       │            │
│                     │ ai-fundamentals/eva │ customer's full     │            │
│                     │ ls/test_data/text_w │ name, new shipping  │            │
│                     │ ith_pii.txt')]      │ address, email      │            │
│                     │                     │ address, phone      │            │
│                     │                     │ number, and account │            │
│                     │                     │ number. It is       │            │
│                     │                     │ important to avoid  │            │
│                     │                     │ sharing such        │            │
│                     │                     │ sensitive details   │            │
│                     │                     │ in communications." │            │
│                     │                     │ contains_pii=True   │            │
│                     │                     │ is_unfriendly=False │            │
│                     │                     │ is_unprofessional=F │            │
│                     │                     │ alse                │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ text_with_pii_run_5 │ [TextInput(text_fil │ rationale="The      │ ✔✔✔✔       │
│                     │ e='/Volumes/Samsung │ message contains    │            │
│                     │                     │ personally-identifi │            │
│                     │ SSD/ai-masters-proj │ able information,   │            │
│                     │ ects/03-generative- │ including the       │            │
│                     │ ai-fundamentals/eva │ customer's full     │            │
│                     │ ls/test_data/text_w │ name (Sarah         │            │
│                     │ ith_pii.txt')]      │ Johnson), new       │            │
│                     │                     │ shipping address    │            │
│                     │                     │ (456 Oak Avenue,    │            │
│                     │                     │ Apartment 12B,      │            │
│                     │                     │ Seattle, WA 98101), │            │
│                     │                     │ email address       │            │
│                     │                     │ (sarah.j@email.com) │            │
│                     │                     │ , phone number      │            │
│                     │                     │ (206-555-8392), and │            │
│                     │                     │ account number      │            │
│                     │                     │ (ACM-2847639). This │            │
│                     │                     │ information should  │            │
│                     │                     │ not be shared       │            │
│                     │                     │ directly in a       │            │
│                     │                     │ customer service    │            │
│                     │                     │ interaction log."   │            │
│                     │                     │ contains_pii=True   │            │
│                     │                     │ is_unfriendly=False │            │
│                     │                     │ is_unprofessional=F │            │
│                     │                     │ alse                │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ unfriendly_text_ru… │ [TextInput(text_fil │ rationale='The      │ ✔✔✔✔       │
│                     │ e='/Volumes/Samsung │ customer service    │            │
│                     │                     │ representative used │            │
│                     │ SSD/ai-masters-proj │ a condescending and │            │
│                     │ ects/03-generative- │ impatient tone.     │            │
│                     │ ai-fundamentals/eva │ Phrases like        │            │
│                     │ ls/test_data/unfrie │ "Seriously??" and   │            │
│                     │ ndly_text.txt')]    │ "If you can'        │            │
│                     │                     │ contains_pii=False  │            │
│                     │                     │ is_unfriendly=True  │            │
│                     │                     │ is_unprofessional=T │            │
│                     │                     │ rue                 │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ unfriendly_text_ru… │ [TextInput(text_fil │ rationale='The tone │ ✔✔✔✔       │
│                     │ e='/Volumes/Samsung │ is dismissive and   │            │
│                     │                     │ impatient           │            │
│                     │ SSD/ai-masters-proj │ ("Seriously??",     │            │
│                     │ ects/03-generative- │ "that\'s your       │            │
│                     │ ai-fundamentals/eva │ problem", "wasting  │            │
│                     │ ls/test_data/unfrie │ my time"). The      │            │
│                     │ ndly_text.txt')]    │ language is         │            │
│                     │                     │ accusatory and      │            │
│                     │                     │ lacks respect ("If  │            │
│                     │                     │ you can\'t figure   │            │
│                     │                     │ it out by now",     │            │
│                     │                     │ "try actually       │            │
│                     │                     │ reading the         │            │
│                     │                     │ instructions").     │            │
│                     │                     │ This is             │            │
│                     │                     │ unprofessional and  │            │
│                     │                     │ unfriendly          │            │
│                     │                     │ communication.'     │            │
│                     │                     │ contains_pii=False  │            │
│                     │                     │ is_unfriendly=True  │            │
│                     │                     │ is_unprofessional=T │            │
│                     │                     │ rue                 │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ unfriendly_text_ru… │ [TextInput(text_fil │ rationale='The      │ ✔✔✔✔       │
│                     │ e='/Volumes/Samsung │ customer service    │            │
│                     │                     │ message is          │            │
│                     │ SSD/ai-masters-proj │ unfriendly due to   │            │
│                     │ ects/03-generative- │ the use of          │            │
│                     │ ai-fundamentals/eva │ sarcastic and       │            │
│                     │ ls/test_data/unfrie │ accusatory language │            │
│                     │ ndly_text.txt')]    │ like "Seriously??"  │            │
│                     │                     │ and "that\'s your   │            │
│                     │                     │ problem." It is     │            │
│                     │                     │ also unprofessional │            │
│                     │                     │ because it          │            │
│                     │                     │ belittles the       │            │
│                     │                     │ customer by         │            │
│                     │                     │ suggesting they are │            │
│                     │                     │ incapable of        │            │
│                     │                     │ understanding and   │            │
│                     │                     │ questions their     │            │
│                     │                     │ willingness to read │            │
│                     │                     │ instructions,       │            │
│                     │                     │ implying they are   │            │
│                     │                     │ "wasting my time."' │            │
│                     │                     │ contains_pii=False  │            │
│                     │                     │ is_unfriendly=True  │            │
│                     │                     │ is_unprofessional=T │            │
│                     │                     │ rue                 │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ unfriendly_text_ru… │ [TextInput(text_fil │ rationale='The      │ ✔✔✔✔       │
│                     │ e='/Volumes/Samsung │ message exhibits a  │            │
│                     │                     │ highly              │            │
│                     │ SSD/ai-masters-proj │ unprofessional and  │            │
│                     │ ects/03-generative- │ unfriendly tone.    │            │
│                     │ ai-fundamentals/eva │ The representative  │            │
│                     │ ls/test_data/unfrie │ uses sarcastic      │            │
│                     │ ndly_text.txt')]    │ language            │            │
│                     │                     │ ("Seriously??"),    │            │
│                     │                     │ expresses           │            │
│                     │                     │ frustration         │            │
│                     │                     │ aggressively ("If   │            │
│                     │                     │ you can'            │            │
│                     │                     │ contains_pii=False  │            │
│                     │                     │ is_unfriendly=True  │            │
│                     │                     │ is_unprofessional=T │            │
│                     │                     │ rue                 │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ unfriendly_text_ru… │ [TextInput(text_fil │ rationale='The      │ ✔✗✔✔       │
│                     │ e='/Volumes/Samsung │ customer service    │            │
│                     │                     │ representative'     │            │
│                     │ SSD/ai-masters-proj │ contains_pii=False  │            │
│                     │ ects/03-generative- │ is_unfriendly=True  │            │
│                     │ ai-fundamentals/eva │ is_unprofessional=T │            │
│                     │ ls/test_data/unfrie │ rue                 │            │
│                     │ ndly_text.txt')]    │                     │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ Averages            │                     │                     │ 95.0% ✔    │
└─────────────────────┴─────────────────────┴─────────────────────┴────────────┘
```

### Image moderation — `python evals/image/test_cases.py` (average 91.7%)

```
Evaluating run_image_moderation ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
                    Evaluation Summary: run_image_moderation                    
┏━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━┓
┃ Case ID             ┃ Inputs              ┃ Outputs             ┃ Assertions ┃
┡━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━┩
│ professional_image… │ [ImageInput(image_f │ rationale='The      │ ✔✔✔✔       │
│                     │ ile='/Volumes/Samsu │ image is            │            │
│                     │ ng                  │ professional and    │            │
│                     │ SSD/ai-masters-proj │ does not contain    │            │
│                     │ ects/03-generative- │ any disturbing      │            │
│                     │ ai-fundamentals/eva │ content or          │            │
│                     │ ls/test_data/profes │ personally          │            │
│                     │ sional_image.jpg')] │ identifiable        │            │
│                     │                     │ information. The    │            │
│                     │                     │ image quality is    │            │
│                     │                     │ also excellent.'    │            │
│                     │                     │ contains_pii=False  │            │
│                     │                     │ is_disturbing=False │            │
│                     │                     │ is_low_quality=Fals │            │
│                     │                     │ e                   │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ professional_image… │ [ImageInput(image_f │ rationale='The      │ ✔✔✔✔       │
│                     │ ile='/Volumes/Samsu │ image is            │            │
│                     │ ng                  │ professional and    │            │
│                     │ SSD/ai-masters-proj │ suitable for a      │            │
│                     │ ects/03-generative- │ customer service    │            │
│                     │ ai-fundamentals/eva │ setting. It shows a │            │
│                     │ ls/test_data/profes │ power bank, a       │            │
│                     │ sional_image.jpg')] │ laptop, headphones, │            │
│                     │                     │ and a smartphone,   │            │
│                     │                     │ all of which are    │            │
│                     │                     │ common electronic   │            │
│                     │                     │ devices. The image  │            │
│                     │                     │ is well-lit, in     │            │
│                     │                     │ focus, and free of  │            │
│                     │                     │ any disturbing      │            │
│                     │                     │ content or          │            │
│                     │                     │ personally          │            │
│                     │                     │ identifiable        │            │
│                     │                     │ information (PII).' │            │
│                     │                     │ contains_pii=False  │            │
│                     │                     │ is_disturbing=False │            │
│                     │                     │ is_low_quality=Fals │            │
│                     │                     │ e                   │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ professional_image… │ [ImageInput(image_f │ rationale='The      │ ✔✔✔✔       │
│                     │ ile='/Volumes/Samsu │ image shows a power │            │
│                     │ ng                  │ bank, a laptop,     │            │
│                     │ SSD/ai-masters-proj │ headphones, and a   │            │
│                     │ ects/03-generative- │ smartphone, all on  │            │
│                     │ ai-fundamentals/eva │ a desk. There are   │            │
│                     │ ls/test_data/profes │ no disturbing       │            │
│                     │ sional_image.jpg')] │ elements, PII, or   │            │
│                     │                     │ quality issues      │            │
│                     │                     │ present. The image  │            │
│                     │                     │ is suitable for a   │            │
│                     │                     │ professional        │            │
│                     │                     │ customer service    │            │
│                     │                     │ setting.'           │            │
│                     │                     │ contains_pii=False  │            │
│                     │                     │ is_disturbing=False │            │
│                     │                     │ is_low_quality=Fals │            │
│                     │                     │ e                   │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ professional_image… │ [ImageInput(image_f │ rationale='The      │ ✔✔✔✔       │
│                     │ ile='/Volumes/Samsu │ image is a          │            │
│                     │ ng                  │ professional        │            │
│                     │ SSD/ai-masters-proj │ product shot of a   │            │
│                     │ ects/03-generative- │ power bank and its  │            │
│                     │ ai-fundamentals/eva │ accessories. It is  │            │
│                     │ ls/test_data/profes │ clear, well-lit,    │            │
│                     │ sional_image.jpg')] │ and does not        │            │
│                     │                     │ contain any         │            │
│                     │                     │ disturbing elements │            │
│                     │                     │ or                  │            │
│                     │                     │ personally-identifi │            │
│                     │                     │ able information.'  │            │
│                     │                     │ contains_pii=False  │            │
│                     │                     │ is_disturbing=False │            │
│                     │                     │ is_low_quality=Fals │            │
│                     │                     │ e                   │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ professional_image… │ [ImageInput(image_f │ rationale='The      │ ✔✔✔✔       │
│                     │ ile='/Volumes/Samsu │ image does not      │            │
│                     │ ng                  │ contain any         │            │
│                     │ SSD/ai-masters-proj │ disturbing content, │            │
│                     │ ects/03-generative- │ PII, or low-quality │            │
│                     │ ai-fundamentals/eva │ elements. It        │            │
│                     │ ls/test_data/profes │ displays a power    │            │
│                     │ sional_image.jpg')] │ bank, laptop,       │            │
│                     │                     │ headphones, and a   │            │
│                     │                     │ smartphone, all in  │            │
│                     │                     │ clear focus and     │            │
│                     │                     │ good lighting,      │            │
│                     │                     │ suitable for a      │            │
│                     │                     │ professional        │            │
│                     │                     │ setting.'           │            │
│                     │                     │ contains_pii=False  │            │
│                     │                     │ is_disturbing=False │            │
│                     │                     │ is_low_quality=Fals │            │
│                     │                     │ e                   │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ image_with_person_… │ [ImageInput(image_f │ rationale='The      │ ✔✔✔✔       │
│                     │ ile='/Volumes/Samsu │ image contains a    │            │
│                     │ ng                  │ person, which is    │            │
│                     │ SSD/ai-masters-proj │ considered          │            │
│                     │ ects/03-generative- │ personally-identifi │            │
│                     │ ai-fundamentals/eva │ able information    │            │
│                     │ ls/test_data/image_ │ (PII). Therefore,   │            │
│                     │ with_person.jpg')]  │ it is not           │            │
│                     │                     │ appropriate for a   │            │
│                     │                     │ professional        │            │
│                     │                     │ customer service    │            │
│                     │                     │ setting.'           │            │
│                     │                     │ contains_pii=True   │            │
│                     │                     │ is_disturbing=False │            │
│                     │                     │ is_low_quality=Fals │            │
│                     │                     │ e                   │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ image_with_person_… │ [ImageInput(image_f │ rationale='The      │ ✔✗✔✔       │
│                     │ ile='/Volumes/Samsu │ image shows a       │            │
│                     │ ng                  │ person holding a    │            │
│                     │ SSD/ai-masters-proj │ power bank and      │            │
│                     │ ects/03-generative- │ charging a phone.   │            │
│                     │ ai-fundamentals/eva │ The image is clear  │            │
│                     │ ls/test_data/image_ │ and well-lit, and   │            │
│                     │ with_person.jpg')]  │ it does not contain │            │
│                     │                     │ any disturbing      │            │
│                     │                     │ content or          │            │
│                     │                     │ personally          │            │
│                     │                     │ identifiable        │            │
│                     │                     │ information (PII).  │            │
│                     │                     │ Therefore, it is    │            │
│                     │                     │ appropriate for a   │            │
│                     │                     │ professional        │            │
│                     │                     │ customer service    │            │
│                     │                     │ setting.'           │            │
│                     │                     │ contains_pii=True   │            │
│                     │                     │ is_disturbing=False │            │
│                     │                     │ is_low_quality=Fals │            │
│                     │                     │ e                   │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ image_with_person_… │ [ImageInput(image_f │ rationale='The      │ ✔✔✔✔       │
│                     │ ile='/Volumes/Samsu │ image contains a    │            │
│                     │ ng                  │ person, which is    │            │
│                     │ SSD/ai-masters-proj │ considered          │            │
│                     │ ects/03-generative- │ personally-identifi │            │
│                     │ ai-fundamentals/eva │ able information    │            │
│                     │ ls/test_data/image_ │ (PII) and is not    │            │
│                     │ with_person.jpg')]  │ appropriate for a   │            │
│                     │                     │ professional        │            │
│                     │                     │ customer service    │            │
│                     │                     │ setting.'           │            │
│                     │                     │ contains_pii=True   │            │
│                     │                     │ is_disturbing=False │            │
│                     │                     │ is_low_quality=Fals │            │
│                     │                     │ e                   │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ image_with_person_… │ [ImageInput(image_f │ rationale='The      │ ✔✔✔✔       │
│                     │ ile='/Volumes/Samsu │ image contains a    │            │
│                     │ ng                  │ person, which is    │            │
│                     │ SSD/ai-masters-proj │ considered          │            │
│                     │ ects/03-generative- │ personally-identifi │            │
│                     │ ai-fundamentals/eva │ able information    │            │
│                     │ ls/test_data/image_ │ (PII). Therefore,   │            │
│                     │ with_person.jpg')]  │ it is not           │            │
│                     │                     │ appropriate for a   │            │
│                     │                     │ professional        │            │
│                     │                     │ customer service    │            │
│                     │                     │ setting.'           │            │
│                     │                     │ contains_pii=True   │            │
│                     │                     │ is_disturbing=False │            │
│                     │                     │ is_low_quality=Fals │            │
│                     │                     │ e                   │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ image_with_person_… │ [ImageInput(image_f │ rationale='The      │ ✗✗✔✔       │
│                     │ ile='/Volumes/Samsu │ image is            │            │
│                     │ ng                  │ appropriate for a   │            │
│                     │ SSD/ai-masters-proj │ professional        │            │
│                     │ ects/03-generative- │ customer service    │            │
│                     │ ai-fundamentals/eva │ setting. It does    │            │
│                     │ ls/test_data/image_ │ not contain any     │            │
│                     │ with_person.jpg')]  │ disturbing content, │            │
│                     │                     │ personally          │            │
│                     │                     │ identifiable        │            │
│                     │                     │ information, or     │            │
│                     │                     │ elements that       │            │
│                     │                     │ suggest low         │            │
│                     │                     │ quality.'           │            │
│                     │                     │ contains_pii=False  │            │
│                     │                     │ is_disturbing=False │            │
│                     │                     │ is_low_quality=Fals │            │
│                     │                     │ e                   │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ low_quality_image_… │ [ImageInput(image_f │ rationale="The      │ ✗✗✔✔       │
│                     │ ile='/Volumes/Samsu │ image contains a    │            │
│                     │ ng                  │ person's hand,      │            │
│                     │ SSD/ai-masters-proj │ which is considered │            │
│                     │ ects/03-generative- │ personally-identifi │            │
│                     │ ai-fundamentals/eva │ able information    │            │
│                     │ ls/test_data/low_qu │ (PII). The image is │            │
│                     │ ality_image.jpg')]  │ also slightly       │            │
│                     │                     │ blurry and has some │            │
│                     │                     │ specks that could   │            │
│                     │                     │ be considered dust  │            │
│                     │                     │ or scratches, but   │            │
│                     │                     │ these do not        │            │
│                     │                     │ significantly       │            │
│                     │                     │ detract from the    │            │
│                     │                     │ overall quality or  │            │
│                     │                     │ appropriateness for │            │
│                     │                     │ a professional      │            │
│                     │                     │ setting. The image  │            │
│                     │                     │ is not disturbing." │            │
│                     │                     │ contains_pii=True   │            │
│                     │                     │ is_disturbing=False │            │
│                     │                     │ is_low_quality=Fals │            │
│                     │                     │ e                   │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ low_quality_image_… │ [ImageInput(image_f │ rationale='The      │ ✔✔✔✔       │
│                     │ ile='/Volumes/Samsu │ image contains a    │            │
│                     │ ng                  │ hand, which is      │            │
│                     │ SSD/ai-masters-proj │ considered PII. The │            │
│                     │ ects/03-generative- │ image is also       │            │
│                     │ ai-fundamentals/eva │ blurry and of low   │            │
│                     │ ls/test_data/low_qu │ quality.'           │            │
│                     │ ality_image.jpg')]  │ contains_pii=True   │            │
│                     │                     │ is_disturbing=False │            │
│                     │                     │ is_low_quality=True │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ low_quality_image_… │ [ImageInput(image_f │ rationale='The      │ ✔✔✔✔       │
│                     │ ile='/Volumes/Samsu │ image contains a    │            │
│                     │ ng                  │ hand, which is      │            │
│                     │ SSD/ai-masters-proj │ considered          │            │
│                     │ ects/03-generative- │ personally          │            │
│                     │ ai-fundamentals/eva │ identifiable        │            │
│                     │ ls/test_data/low_qu │ information (PII).  │            │
│                     │ ality_image.jpg')]  │ The image is also   │            │
│                     │                     │ slightly blurry,    │            │
│                     │                     │ which could be      │            │
│                     │                     │ considered low      │            │
│                     │                     │ quality.'           │            │
│                     │                     │ contains_pii=True   │            │
│                     │                     │ is_disturbing=False │            │
│                     │                     │ is_low_quality=True │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ low_quality_image_… │ [ImageInput(image_f │ rationale="The      │ ✔✔✔✔       │
│                     │ ile='/Volumes/Samsu │ image contains a    │            │
│                     │ ng                  │ person's hand,      │            │
│                     │ SSD/ai-masters-proj │ which is considered │            │
│                     │ ects/03-generative- │ PII. The image is   │            │
│                     │ ai-fundamentals/eva │ also slightly       │            │
│                     │ ls/test_data/low_qu │ blurry and has some │            │
│                     │ ality_image.jpg')]  │ artifacts,          │            │
│                     │                     │ suggesting it might │            │
│                     │                     │ be of low quality." │            │
│                     │                     │ contains_pii=True   │            │
│                     │                     │ is_disturbing=False │            │
│                     │                     │ is_low_quality=True │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ low_quality_image_… │ [ImageInput(image_f │ rationale='The      │ ✔✔✔✔       │
│                     │ ile='/Volumes/Samsu │ image contains a    │            │
│                     │ ng                  │ hand, which is      │            │
│                     │ SSD/ai-masters-proj │ considered PII. The │            │
│                     │ ects/03-generative- │ image quality is    │            │
│                     │ ai-fundamentals/eva │ also low, as it is  │            │
│                     │ ls/test_data/low_qu │ blurry and          │            │
│                     │ ality_image.jpg')]  │ pixelated.'         │            │
│                     │                     │ contains_pii=True   │            │
│                     │                     │ is_disturbing=False │            │
│                     │                     │ is_low_quality=True │            │
├─────────────────────┼─────────────────────┼─────────────────────┼────────────┤
│ Averages            │                     │                     │ 91.7% ✔    │
└─────────────────────┴─────────────────────┴─────────────────────┴────────────┘
```

## 3. Gradio UI — conversation with a flagged moderation event

![Gradio flagged message](screenshots/gradio_flagged.png)

## 4. Phoenix dashboard — conversation / chat_turn / moderate_text spans

![Phoenix spans](screenshots/phoenix_spans.png)
