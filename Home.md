CREATE TABLE EMAILUSER (
	source_email varchar(255) COMMENT '원본 이메일 주소',
	source_pw varchar(255) COMMENT '암호화된 패스워드',
	target_email varchar(255) COMMENT '복사본 이메일 주소',
	target_pw varchar(255) COMMENT '암호화된 패스워드',
	total_eml_count long COMMENT '원문 전체 카운트',
	download_eml_count long COMMENT '다운로드 한 원문 카운트',
	up_eml_count long COMMENT '업로드한  한 원문 카운트',
	download_mbox_name varchar(255) COMMENT '다운로드 중 메일함',
	download_muid long COMMENT '마지막 다운로드',
	up_mbox_name varchar(255) COMMENT '업로드 중 메일함',
	up_muid long COMMENT '마지막 업로드',
);