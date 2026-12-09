# Python 3.13이 들어 있는 이미지에서 시작
FROM public.ecr.aws/docker/library/python:3.13-slim
WORKDIR /app
COPY . .
# line은 데이터를 보내기만 하므로 EXPOSE가 없다
CMD ["python", "line.py"]