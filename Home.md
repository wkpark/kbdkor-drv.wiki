KBDKOR-DRV Project
------------------
KBDKOR 키보드 드라이버 프로젝트는 윈도우 `kbdkor.dll` stub 키보드 드라이버를 흉내내기 위해 만들어진 프로젝트입니다.
2010년경, MSKLC를 이용하여 새나루를 위한 키보드 드라이버인 `kbddrv.dll` (드보락) 및 `kbdcmk.dll` (콜맥)용 키보드 드라이버를 만들어, 한자/한글키를 추가하고, DDK 소스의 일본어 키보드 드라이버 등을 참조해 stub 드라이버를 흉내내는 아주 기본적인 키보드 드라이버를 만들어둔 상태였다가, 최근에 `KBDEdit.exe`프로젝트를 발견하고 이를 이용하면 NLS키를 보다 쉽게 추가 및 테스트할 수 있었으며, 이를 좀더 정리하여 키보드 드라이버를 공개할 수 있게 되었습니다.

- `kbd101k.dll` : `kbd101a.dll` 그대로 가져온 것. NLS키에 `VK_OEM_PLUS`과 함께 `VK_OEM_3`를 추가 + 소스코드상으로 `VK_SPACE`도 가능함. `KBD_TYPE=10`
- `kbd101kb.dll` : `kbd101b.dll`을 그대로 가져온 것. 소스코드는 `kbd101k.c`와 동일하며, `KBD_TYPE=11`
- `kbd101kc.dll` : `kbd101c.dll`을 그대로 가져온 것. 소스코드는 `kbd101k.c`와 동일하며, `KBD_TYPE=12`
- `kbd103k.dll` : `kbd103.dll`을 그대로 가져온 것. 소스코드는 `kbd101k.c`와 동일하며, `KBD_TYPE=13`
- `kbd101h.dll` : `kbd101k.c`를 변형하여, 두벌식 한글 하드웨어 키코드를 추가함. (공개예정)
- `kbd101s.dll` : `kbd101k.c`를 변형하여, 세벌식 최종 한글 하드웨어 키코드를 추가함. (공개예정)
- `kbdkorm.dll` : `kbdkor.dll`의 간략 버전. `kobkor.dll` stub 키보드 드라이버의 복잡한(?) 부분을 버리고, 간단한 껍데기 기능만 하는 키보드 드라이버. `kbdkor.dll`의 복잡한 처리 과정을 생략하고 새나루 한글 키보드 드라이버 전용 `kbdkor.dll`을 만든 것으로 생각하면 됩니다. (공개예정)

하드웨어 한글 키코드 입력이 가능한 키보드 드라이버의 경우 비록 시범적 키보드 드라이버이기는 하나, 세벌식으로 만든 한글 하드웨어 키보드 드라이버는 입력기(IME 혹은 TSF) 의존 없이도 첫가끝 한글을 입력하는 것이 가능합니다. 하드웨어 키보드 드라이버이므로 키코드가 영문 알파벳으로 입력되는 것이 아닌 유니코드 한글 자모 (일명 첫가끝) 코드로 입력이 됩니다. 

참고 사이트
-------

참고한 사이트는 다음과 같습니다.
- KBDEdit.exe http://www.kbdedit.com/
- KBDEdit.exe 사이트의 NLS키 설명 http://www.kbdedit.com/manual/low_level_special_nls_functions.html#advanced_nls_functions
- KBDEdit.exe NLS키 편집 설명 http://www.kbdedit.com/manual/low_level_special_nls_functions_editor.html
- MSKLC 다운로드 https://www.microsoft.com/en-us/download/details.aspx?id=102134
- kbd101a.klc (NLS키는 빠져있으나 보다 완전한 KLC 파일) http://kbdlayout.info/kbdkor/download/klc