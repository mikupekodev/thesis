# thesis
AI vs AI ~ What are the differences in abilities between people who are good at problem-solving and those who have a lot of knowledge? ~


chmod +x setup.sh
./setup.sh

ollama serve

ollama pull qwen3.5:9b
ollama run qwen3.5:9b

必ず日本語で回答してください。
以下のC言語プログラムのバグを発見し、
原因と修正方法を簡潔に説明してください。

int a[5];
for(int i=0; i<=5; i++){
    a[i] = i;
}